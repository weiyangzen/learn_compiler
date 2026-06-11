# Research: sources/binutils-gdb/sim/ppc/hw_cpu.h

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_cpu.h`
- Purpose/integration: shared enum defining CPU interrupt port numbers for `hw_cpu.c` and interrupt wiring.
- Important symbols/risks/study notes: defines `hw_cpu_hard_reset`, `hw_cpu_soft_reset`, `hw_cpu_external_interrupt`, `hw_cpu_machine_check_interrupt`, `hw_cpu_system_management_interrupt`, and `hw_cpu_nr_interrupt_ports`; callers must match this numbering exactly.
