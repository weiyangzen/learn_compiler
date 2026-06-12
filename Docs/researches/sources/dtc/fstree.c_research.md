# Research: sources/dtc/fstree.c

## Purpose
`fstree.c` converts a filesystem directory tree into DTC's live device-tree representation. Regular files become properties, directories become child nodes, and the resulting structure is wrapped in a `dt_info`.

## Important APIs/Data Structures
- `read_fstree()` is the recursive filesystem walker.
- `dt_from_fs()` names the root node and returns the finished `struct dt_info`.
- The file constructs `struct node` and `struct property` objects through helpers defined elsewhere in the compiler.

## Control Flow
`read_fstree()` opens a directory, iterates `readdir()`, skips `.` and `..`, calls `stat()` on each entry, and branches by file type. Regular files are opened as binary blobs and copied into property values. Directories recurse into `read_fstree()`, are renamed to the directory basename, and are attached as children. `dt_from_fs()` wraps the resulting tree with root name `""` and computes a best-effort boot CPU ID.

## Dependencies
The file depends on POSIX directory and stat APIs plus DTC internals from `dtc.h` for node/property construction, path joining, and `build_dt_info()`.

## Integration Points
This is one of the alternative front ends for building the compiler's in-memory tree. Its output feeds the same downstream flattening code used for normal source parsing.

## Risks
Only regular files and directories are handled; other filesystem object types are silently ignored. Regular-file contents are copied verbatim into properties without schema awareness, so invalid filesystem input can still produce a syntactically valid but semantically odd tree. Open failures only warn for individual files, which can yield partially populated trees.

## Test/Build Signals
`fstree.c` is compiled into the main `dtc` executable. There are no direct tests in the file, so coverage depends on higher-level compiler tests that exercise filesystem-backed input modes.
