# Research: sources/bpf-next/fs/pstore/Kconfig

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/Kconfig`
- Purpose: declares pstore feature selection, defaults, and backend/frontend configuration knobs.
- Important symbols/config: top-level `PSTORE`; frontends `PSTORE_CONSOLE`, `PSTORE_PMSG`, `PSTORE_FTRACE`; backends `PSTORE_RAM`, `PSTORE_BLK`, helper `PSTORE_ZONE`; compression toggle `PSTORE_COMPRESS`; sizing options like `PSTORE_DEFAULT_KMSG_BYTES` and `PSTORE_BLK_*_SIZE`.
- Dependencies: gates features on `BLOCK`, `HAS_IOMEM`, `FUNCTION_TRACER`, `DEBUG_FS`, and selects support libraries such as zlib and Reed-Solomon ECC.
- Integration role: controls which objects in `fs/pstore/Makefile` build and which runtime code paths become available in platform/ram/blk/ftrace/pmsg modules.
- Risks: many size options must align to backend constraints; `PSTORE_BLK` can be configured by both Kconfig and module parameters, with module parameters winning.
- Study notes: this file is the feature matrix for the whole pstore subtree; reading it first clarifies which code in later `.c` files is optional vs always built.
