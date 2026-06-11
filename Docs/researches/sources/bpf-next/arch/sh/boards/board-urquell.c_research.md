# Research: sources/bpf-next/arch/sh/boards/board-urquell.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/sh/boards/board-urquell.c`
Board support for the SH7786 Urquell platform. It registers heartbeat, an `smc91x` NIC, and NOR flash, enables USB-related GPIOs, unmasks LAN in a board register, defines power-off and mode-pin/clock init behavior, and registers SH-X3 SMP ops in setup; dependencies include GPIO, flash, network, raw board regs, and SMP hooks. Integration role is legacy board bring-up with SMP-aware setup; risks are direct board-register semantics and conditional clock init based on mode pins. Study note: `urquell_mode_pins()` reads live board state instead of synthesizing defaults.
