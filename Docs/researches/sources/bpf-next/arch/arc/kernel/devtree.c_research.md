# Research: sources/bpf-next/arch/arc/kernel/devtree.c

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/devtree.c`
This file performs early machine selection from a flattened device tree using `setup_machine_fdt()`, `early_init_dt_scan()`, and `of_flat_dt_match_machine()`. Under `CONFIG_SERIAL_EARLYCON` it also infers a fixed early UART base clock for a small set of compatible roots via `arc_set_early_base_baud()`. Integration-wise it binds boot-time DT contents to ARC `machine_desc` callbacks and early console setup. Risk: clock defaults are board-specific heuristics; unsupported compatibles fall back to 50 MHz.
