# Research: sources/bpf-next/security/ipe/ipe.c

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/ipe/ipe.c`
- Purpose: top-level IPE LSM registration and blob-layout definition.
- Important symbols: global `ipe_enabled`; `ipe_blobs` sizing table; `ipe_lsmid`; accessors `ipe_sb()`, optional `ipe_bdev()`, optional `ipe_inode()`; hook table `ipe_hooks[]`; `ipe_init()` and `DEFINE_LSM(ipe)`.
- Dependencies/config: LSM framework, `uapi/linux/lsm.h`, optional blob sizes keyed by property configs, and generated `ipe_boot_policy`.
- Integration role: entry point that enables the LSM, registers hooks, and loads the built-in boot policy into `ipe_active_policy`.
- Risks/study notes: blob accessors compute offsets from `s_security`/`bd_security`/`i_security` using `ipe_blobs` sizes, so layout correctness is critical; built-in boot policy load failures abort LSM init.
