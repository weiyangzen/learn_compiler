# Research: sources/bpf-next/arch/arm/include/asm/prom.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/prom.h`
Purpose: DT/FDT machine discovery hooks. Key symbols/config: `setup_machine_fdt()` and `arm_dt_init_cpu_maps()` under `CONFIG_OF`, with no-op fallbacks otherwise. Dependencies/integration: boot code uses this when booting from flattened device tree. Risks/study notes: intentionally minimal facade around OF-specific boot logic.
