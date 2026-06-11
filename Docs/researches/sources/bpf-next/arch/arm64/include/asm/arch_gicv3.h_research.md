# Research: sources/bpf-next/arch/arm64/include/asm/arch_gicv3.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/arch_gicv3.h`
- Purpose: Low-level arm64 GICv3 system-register accessors and architectural quirks handling.
- Important symbols/config: `gic_read_iar_common`, `gic_read_iar_cavium_thunderx`, `gic_write_dir`, `gic_write_sre`, `gic_prio_masking_enabled`, `gic_has_relaxed_pmr_sync`. Dependencies include alternatives/cpucaps, barrier helpers, and `SYS_ICC_*` sysregs. Risks/study notes: `gic_read_iar()` can patch in the ThunderX workaround, so interrupt acknowledge behavior is capability-dependent; PMR masking sync semantics are also feature-gated.
