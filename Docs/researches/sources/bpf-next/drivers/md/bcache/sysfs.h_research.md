# Research: sources/bpf-next/drivers/md/bcache/sysfs.h

Source group: `group-002075-79ae73c0b5fe`
Grouped report: `Docs/researches/groups/group-002075-79ae73c0b5fe_research.md`

## `sources/bpf-next/drivers/md/bcache/sysfs.h`
- Purpose: Macro layer for defining bcache sysfs attributes, ktypes, and standardized show/store helpers.
- Important symbols/configuration: `KTYPE`, `SHOW`, `STORE`, `SHOW_LOCKED`, and `STORE_LOCKED` generate the sysfs plumbing; `read_attribute`, `write_attribute`, `rw_attribute` define attribute objects; `sysfs_print*`, `sysfs_strtoul*`, `strtoul_or_return`, and `strtoi_h_or_return` centralize formatting and parsing behavior.
- Dependencies/integration: Assumes global `bch_register_lock` exists and that helpers like `bch_hprint()`, `strtoi_h()`, and `sysfs_emit()` are available. This header is the common ABI-construction layer used throughout `sysfs.c`.
- Risks: These macros hide control flow with early `return`, so handler readability depends on knowing the macro contract. `sysfs_print()` uses type matching on `typeof(var)`, which is convenient but brittle if a caller passes an unexpected type.
- Study notes: Read this before `sysfs.c`; most of the apparent magic there comes from these macros, especially the per-attribute dispatch style.
