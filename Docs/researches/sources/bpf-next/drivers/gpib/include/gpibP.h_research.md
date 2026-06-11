# Research: sources/bpf-next/drivers/gpib/include/gpibP.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/include/gpibP.h`
Internal core header exposing driver registration, PCI matching helpers, pseudo-IRQ helpers, event queue functions, and global core state (`board_array`, `registered_drivers`). It sits above `gpib_types.h`, `gpib_proto.h`, `gpib_cmd.h`, and Linux GPIB userspace ABI headers, so most drivers include this rather than lower-level pieces directly. Research focus should be the boundary: board drivers implement `gpib_interface`, core code consumes it.
