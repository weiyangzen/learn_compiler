# Research: sources/bpf-next/arch/s390/hypfs/hypfs_diag_fs.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag_fs.c`
- Purpose: converts DIAG 204/224 raw LPAR data into structured hypfs directories/files.
- Important symbols: a large set of `*_size`/`*_field` accessor helpers abstracts simple vs extended DIAG 204 layouts; `hypfs_create_lpar_files()` and `hypfs_create_phys_files()` build `systems/*/cpus/*` and physical `cpus/*`; `diag224_get_name_table()` fetches CPU type-name table below 2GB; `hypfs_diag_create_files()` populates `systems`, optional physical CPU view, and `hyp/type`.
- Dependencies/integration: consumes `diag204_get_buffer/store` and `diag224()`; only initializes DIAG 224 name table on LPAR machines.
- Risks/study notes: structure walking is pointer-arithmetic heavy and assumes probed DIAG format consistency. CPU type-name table is EBCDIC-decoded in-place and referenced by index values found in DIAG 204 records.
