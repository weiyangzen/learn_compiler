# Research: sources/binutils-gdb/sim/mn10300/dv-mn103iop.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mn10300/dv-mn103iop.c`
MN103002 I/O port 0-3 device model with output, mode, direction/control, dedicated-function selection, and pin registers.

Important symbols/configuration:
- `struct mn103iop` holds five mapped register blocks and four `mn10300_ioport` instances
- `mn103iop_finish` initializes default register values, especially `port[2].output_mode`, `p2ss`, `p4ss`
- `decode_addr` maps offsets to `P*OUT`, `P*MD`, `P*DIR`, `P*IN`, `P2SS`, `P4SS`
- Read/write helpers enforce per-register width and writable-bit restrictions

Dependencies/integration:
- Uses only the generic hardware/bus framework here; no port-event wiring is exposed in the visible code
- Register placement is configured entirely through the `reg` property

Risks:
- Model is mostly register storage with validation; no visible external pin behavior or edge propagation
- Many accesses abort on unsupported widths or writes to read-only fields
- `port[i].event` exists but is unused in the visible code

Study notes:
- Treat as a memory-mapped register block model first; external electrical behavior is not visible here
- Pay attention to which bits are writable on P3/P2SS/P4SS
