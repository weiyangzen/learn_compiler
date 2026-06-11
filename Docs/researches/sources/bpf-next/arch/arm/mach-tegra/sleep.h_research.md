# Research: sources/bpf-next/arch/arm/mach-tegra/sleep.h

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-tegra/sleep.h`
- Purpose: shared macros/prototypes for Tegra suspend/hotplug assembly and C code.
- Important symbols: virtual-address derivations `TEGRA_*_VIRT`, scratch offsets, cache-flush flags, and assembler macros like `cpu_to_halt_reg`, `cpu_to_csr_reg`, `cpu_id`, `mov32`, `exit_smp`, `tegra_get_soc_id`.
- Dependencies/integration: included across all Tegra sleep/reset assembly.
- Risks/study notes: these address and macro definitions are foundational; any mismatch propagates into multiple critical low-level paths.
