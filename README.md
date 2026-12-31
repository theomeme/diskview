# diskview

Shows what is using disk space, written in [Blood](https://github.com/anomalyco/blood).
It only reads: nothing is ever deleted or changed.

- Largest folders, with the subfolders that explain them
- Caches and build folders (`node_modules`, Rust `target`, Python environments, `.cache`, and on macOS `~/Library/Caches` and Xcode `DerivedData`), with how long they have been unchanged
- Largest files
- Identical files, with `--dupes`

## Build and run

Needs Blood 0.0.28 and Clang 16 or newer.

```sh
blood build -o diskview
./diskview ~
./diskview --dupes -n 20 ~/Downloads
```

| Option | Meaning |
|---|---|
| `-n`, `--top N` | Rows per section (default 10) |
| `-d`, `--dupes` | Find identical files of 1 MiB or more; reads their contents |
| `--cross` | Include other filesystems and btrfs subvolumes |

## How it counts

- Sizes are allocated disk blocks, like `du -x`, so sparse files show their real cost.
- Hard links are counted once, and symlinks are not followed.
- On btrfs, compressed or reflinked files can use less space than reported.
- On APFS (macOS), cloned files, such as those made with Finder's Duplicate, are each counted in full even though they share space.
- Folders that cannot be read are counted and reported.

## macOS

Tested on Apple Silicon. Intel Macs are untested, and Blood has no prebuilt compiler for them.

macOS protects parts of `~/Library`. To include them, give your terminal Full Disk Access in
System Settings > Privacy & Security.

## Tests

```sh
blood check && blood lint && blood test
```

## License

[MIT](LICENSE)
