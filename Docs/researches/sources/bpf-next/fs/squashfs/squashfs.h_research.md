# Research: sources/bpf-next/fs/squashfs/squashfs.h

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/squashfs.h`
- Purpose: internal public header for the SquashFS subsystem.
- Important symbols: logging macros, `SQUASHFS_READ_PAGES` policy macro, function prototypes, `struct squashfs_decompressor_thread_ops`.
- Dependencies: configuration symbols and types from other SquashFS headers.
- Integration role: ties all source files together and centralizes the build-dependent thread-op exports.
- Risks: `SQUASHFS_READ_PAGES` becomes `0` when direct file decompression is configured, which disables allocation of the read-page cache path.
- Study notes: many files include this header as the internal API surface rather than including each other directly.
