# Research: sources/bpf-next/drivers/gpib/ines/ines.h

Source group: `group-001306-cc0fcac85df0`
Grouped report: `Docs/researches/groups/group-001306-cc0fcac85df0_research.md`

## `sources/bpf-next/drivers/gpib/ines/ines.h`
Board-private definitions for Ines GPIB hardware: `struct ines_priv`, PCI chip variants, inline port accessors, extended FIFO/counter/monitor registers, and extended AUX/config bits layered on top of `nec7210`. It depends on `nec7210.h`, `gpibP.h`, and PCI-bridge headers. Study note: accelerated transfers are driven by the extra FIFO and transfer-counter registers, not by the base NEC7210 engine alone.
