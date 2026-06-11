# Research: sources/bpf-next/arch/s390/hypfs/hypfs_diag.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag.c`
- Purpose: probes and captures LPAR hypervisor accounting via DIAG 204, and exports raw extended data to debugfs plus structured hypfs content through fs helpers.
- Important symbols: persistent probe results `diag204_store_sc`, `diag204_info_type`, cached `diag204_buf`; `diag204_get_buffer()` allocates either one-page simple or multi-page extended buffer; `diag204_probe()` tries STIB7, then STIB6, then STIB4; `diag204_store()` retries on `-EBUSY`; debugfs payload wraps raw data with `dbfs_d204_hdr`.
- Dependencies/integration: uses `diag204()` and `diag204_has_bif()`, creates debugfs file only for extended format, and delegates tree-building to `hypfs_diag_fs_init()`.
- Risks/study notes: extended buffer size can be large and is probed from firmware. Simple vs extended format bifurcation is foundational for consumers, which is why `hypfs_diag_fs.c` uses accessor wrappers instead of direct struct access.
