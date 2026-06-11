# Research: sources/bpf-next/arch/sparc/mm/srmmu_access.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/srmmu_access.S`
Purpose: tiny assembly wrappers for SRMMU register access, implemented in patchable form so LEON and Sun variants can switch ASIs at runtime. Important symbols: `srmmu_get_mmureg`, `srmmu_set_mmureg`, `srmmu_set_ctable_ptr`, `srmmu_set_context`, `srmmu_get_context`, `srmmu_get_fstatus`, `srmmu_get_faddr`; `LEON_PI`/`SUN_PI_` macros provide instruction patch points. Dependencies/integration: used directly by `srmmu.c` and chip init code; relies on `pgtsrmmu.h` register offsets and `asi.h` ASI definitions. Risks/study notes: these are ABI-critical low-level entry points; register encoding or patching mistakes would break all MMU state transitions.
