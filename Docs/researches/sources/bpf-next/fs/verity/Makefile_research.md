# Research: sources/bpf-next/fs/verity/Makefile

Source group: `group-003682-34429301e140`
Grouped report: `Docs/researches/groups/group-003682-34429301e140_research.md`

## `sources/bpf-next/fs/verity/Makefile`
Purpose: build rules for the fs-verity subsystem.

- Important symbols: core objects are `enable.o`, `hash_algs.o`, `init.o`, `measure.o`, `open.o`, `pagecache.o`, `read_metadata.o`, and `verify.o`; `signature.o` is conditional on `CONFIG_FS_VERITY_BUILTIN_SIGNATURES`.
- Dependencies: tied to the two Kconfig symbols above.
- Integration role: shows the subsystem split: enable path, metadata loading, hashing, verification, measurement, and optional signature support.
- Risks: none directly.
- Study notes: this file gives the reading order; `open.c` and `verify.c` are the structural center.
