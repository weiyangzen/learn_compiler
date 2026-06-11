# Research: sources/bpf-next/arch/microblaze/kernel/prom.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/prom.c`
Early device-tree bootstrap wrapper: scans the FDT, copies `cmd_line` into `boot_command_line` if needed, and allows memblock resizing. It integrates directly with `machine_early_init()` and standard OF early boot; low risk beyond correct FDT placement.
