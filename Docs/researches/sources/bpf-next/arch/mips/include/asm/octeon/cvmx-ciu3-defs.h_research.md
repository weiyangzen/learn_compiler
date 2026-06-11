# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu3-defs.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-ciu3-defs.h`
Purpose: register definitions for CIU3, a newer Octeon interrupt controller with programmable destinations and source tables.

Important symbols/configuration:
- Address macros cover fuse/BIST/control, destination tables (`DESTX_*`), interrupt descriptor tables (`IDTX_*`), interrupt source control (`ISCX_*`), timers, NMI, ECC, and ready/slowdown state.
- Rich union set defines layout of CIU3 control, destination, IDT, source-control, ECC, NMI, and timer registers.
- Fields show CIU3’s model: source entries map to IDTs, which target PP or IO destinations with `intsn`/`intidt`.

Dependencies:
- Uses `CVMX_ADD_IO_SEG()` and fixed-width integer types.

Integration role:
- This is the architectural register interface for CIU3 interrupt routing/programming code.

Risks:
- CIU3 is more programmable than earlier CIUs; wrong `IDT`/destination programming can misroute interrupts system-wide.
- ECC status/control registers imply interrupt RAM protection concerns that software must handle explicitly.

Study notes:
- The important conceptual pieces are `ISCX` source state, `IDTX` indirection, and `DESTX` destinations.
- This file is more self-descriptive than CIU2 because it provides typed register views, not just addresses.
