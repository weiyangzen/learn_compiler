# Research: sources/bpf-next/arch/s390/hypfs/hypfs_diag.h

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/hypfs_diag.h`
- Purpose: DIAG 204 interface header shared between raw/debugfs and filesystem-populating code.
- Important symbols: accessors `diag204_get_info_type()`, `diag204_get_buffer()`, `diag204_store()`, and optional fs init/exit wrappers.
- Dependencies/integration: hides whether filesystem support is compiled in behind inline `IS_ENABLED(CONFIG_S390_HYPFS_FS)` checks.
- Risks/study notes: real DIAG format structs live in `<asm/diag.h>`; this header only exposes control-plane helpers.
