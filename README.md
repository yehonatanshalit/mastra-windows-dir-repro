# mastra build --dir with an absolute path on Windows

Minimal reproduction for a Mastra CLI bug: on Windows, `--dir` with an absolute path is joined to the current
folder, so Mastra looks in a folder that does not exist.

```powershell
npm install
npx mastra build --dir src/mastra                    # works
npx mastra build --dir "$PWD\src\mastra"             # fails: "No index.ts and no file-based primitives found"
```

Both commands name the same folder. Tested on Windows 11 with Node 24 and mastra 1.44.1.

The cause is in `packages/cli/src/commands/build/build.ts` and `dev/dev.ts`:

```ts
const mastraDir = dir ? (dir.startsWith('/') ? dir : join(rootDir, dir)) : join(rootDir, 'src', 'mastra');
```

On Windows an absolute path starts with a drive (`C:\...`), so `join()` makes `C:\project\C:\project\src\mastra`.
`path.resolve(rootDir, dir)` handles both kinds of path on every system.
