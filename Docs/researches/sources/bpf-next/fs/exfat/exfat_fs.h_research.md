# Research: sources/bpf-next/fs/exfat/exfat_fs.h

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/exfat_fs.h`
- Purpose: main internal exFAT API and in-memory type definitions.
- Important symbols/configuration: defines `TYPE_*`, size/layout conversion macros, bitmap/FAT addressing helpers, `struct exfat_sb_info`, `struct exfat_inode_info`, `struct exfat_chain`, `struct exfat_entry_set_cache`, and mount options in `struct exfat_mount_options`.
- Dependencies: includes VFS, NLS, block layer, and UAPI `linux/exfat.h`; function prototypes cover all visible `.c` files.
- Integration role: central contract between exFAT translation units. It carries filesystem state such as allocation bitmap cache, upcase table, inode hash, hints, cluster search pointer, and lock placement.
- Risks/study notes: many invariants are encoded as macros. `ALLOC_NO_FAT_CHAIN` versus `ALLOC_FAT_CHAIN` changes how almost every walker/allocation path behaves. `exfat_chain_advance()` mutates both `dir` and `size`, so callers must understand it as a consuming iterator, not a pure lookup.
