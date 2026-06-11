# Research: sources/binutils-gdb/sim/ppc/hw_cpu.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_cpu.c`
- Purpose/integration: device-tree wrapper that connects simulator interrupt nets to a specific `cpu` instance.
- Important symbols/risks/study notes: `hw_cpu_init_address` resolves `cpu-nr` to `psim_cpu`, and `hw_cpu_interrupt_event` currently only handles `hw_cpu_external_interrupt` via `external_interrupt`; interrupt ports are declared in `hw_cpu_interrupt_ports`. Risk: most interrupt types listed in the descriptor are not implemented and hard-error if exercised.
