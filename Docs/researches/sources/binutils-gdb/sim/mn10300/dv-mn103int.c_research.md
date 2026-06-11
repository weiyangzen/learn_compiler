# Research: sources/binutils-gdb/sim/mn10300/dv-mn103int.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mn10300/dv-mn103int.c`
MN103002 interrupt controller device model, including NMI groups, level-triggered groups, ICR/IAGR/EXTMD register blocks, and CPU-facing `nmi`/`level` signaling.

Important symbols/configuration:
- `struct mn103int_group` stores level, enable/request/input masks, trigger type, and NMI vs level-group classification
- `mn103int_finish` initializes groups and register blocks from the multi-entry `reg` property
- `find_highest_interrupt_group` and `push_interrupt_level` drive CPU-visible priority output
- `mn103int_port_event` handles incoming IRQ lines and CPU `ack`
- `read_icr` / `write_icr`, `read_iagr`, `read_extmd` / `write_extmd` implement the controller register model

Dependencies/integration:
- Uses simulator hardware framework and emits events toward `mn103cpu`
- External devices such as timers/serial controllers are expected to drive named interrupt input ports

Risks:
- Edge-triggered semantics are simplified: any event triggers, not true rising/falling discrimination
- Level-sensitive semantics ignore active-high vs active-low distinctions
- `ioctl` path directly synthesizes a SYSEF/NMI-like request via hardcoded group logic

Study notes:
- Priority is inverted numerically: lower level means higher priority
- The controller’s visible behavior is mostly driven by `request & enable` and the group `level`
