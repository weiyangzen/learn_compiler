# Research: sources/bpf-next/include/linux/fs_dirent.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fs_dirent.h`
Purpose: stable dirent/on-disk file-type conversion contract shared by multiple filesystems.
Key symbols/config: `DT_*`, `FT_*`, `S_DT()`/`S_DT_MASK`, and conversion helpers `fs_ftype_to_dtype()`, `fs_umode_to_ftype()`, `fs_umode_to_dtype()`.
Dependencies/integration: VFS `getdents(2)`/`readdir(3)` exposure and any filesystem reusing this common 3-bit on-disk type encoding.
Risks/study notes: comments are strict that these definitions must not change because they affect userspace ABI and on-disk format. Whiteouts are called out as surfaced as `DT_CHR`, not a distinct on-disk `FT_*`.
