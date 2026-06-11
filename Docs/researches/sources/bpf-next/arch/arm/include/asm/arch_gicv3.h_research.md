# Research: sources/bpf-next/arch/arm/include/asm/arch_gicv3.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/arch_gicv3.h`
Purpose: 32-bit ARM helper header for GICv3 system-register and MMIO accessor abstractions.

Important symbols/configuration: CP15 aliases for ICC_* registers; `CPUIF_MAP()` generates EL1-named read/write helpers; low-level functions `gic_write_dir`, `gic_read_iar`, `gic_write_ctlr`, `gic_write_sgi1r`, etc. Non-atomic 64-bit MMIO helpers implement `gic_write_irouter`, `gits_*`, `gicr_*`, and `gicr_write_vpendbaser()` has special Valid-bit clearing behavior.

Dependencies/integration: Used by ARM GICv3 code paths; depends on barrier, cacheflush, cp15, and non-atomic 64-bit IO helpers.

Risks/study notes: AArch32 lacks reliable 64-bit atomic MMIO, so this header intentionally uses split writes/reads; callers must respect the documented safety assumptions for each register class. Several priority-masking helpers are stubs returning false/warnings on 32-bit ARM.
