# Research: sources/bpf-next/arch/arm/mm/proc.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/proc.c`
Purpose: C-side declaration anchor for assembly-only processor functions so CFI/address-taken metadata exists for proc backends selected by Kconfig. Important symbols: many `cpu_*` prototypes plus `__ADDRESSABLE(...)`; signatures vary by CPU family and by `CONFIG_ARM_LPAE`/`CONFIG_ARM_CPU_SUSPEND`. Dependencies/integration: includes `asm/proc-fns.h` and mirrors Makefile/`struct processor` ordering so assembly symbols are retained and match C call sites. Risks/study notes: this file is mostly bookkeeping, but signature drift versus assembly or `struct processor` layout would be a silent integration bug.
