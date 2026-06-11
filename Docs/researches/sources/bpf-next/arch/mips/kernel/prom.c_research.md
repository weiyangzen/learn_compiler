# Research: sources/bpf-next/arch/mips/kernel/prom.c

Source group: `group-000788-21ca154bfbf9`
Grouped report: `Docs/researches/groups/group-000788-21ca154bfbf9_research.md`

## `sources/bpf-next/arch/mips/kernel/prom.c`
Purpose: Minimal MIPS DT/prom glue for machine naming and OF platform population.

Important symbols/configuration: `mips_set_machine_name`, `mips_get_machine_name`, `__dt_setup_arch`, `__dt_register_buses`, weak `device_tree_init`. All OF logic is under `CONFIG_USE_OF`.

Dependencies/integration: Uses early flat DT scan, platform population, and `dump_stack_set_arch_desc` for crash/backtrace labeling.

Risks: `__dt_register_buses` panics if DT is missing or population fails; static machine-name buffer is fixed-size.

Study notes: Thin layer; main value is seeing where machine name and OF bus population enter the MIPS boot path.
