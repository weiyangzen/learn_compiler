# Research: sources/bpf-next/drivers/ipack/carriers/tpci200.h

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/ipack/carriers/tpci200.h`
- Purpose: hardware description header for TPCI-200 carrier registers, BAR layout, slot constants, and driver-private structs.
- Important symbols: BAR indices, register bitfields (`TPCI200_INT0_EN`, `TPCI200_CLK32`, timeout/error masks), `struct tpci200_regs`, `slot_irq`, `tpci200_infos`, `tpci200_board`.
- Dependencies/integration: consumed by `tpci200.c` and bridges PCI hardware concepts to the generic `linux/ipack.h` API.
- Study notes: comments document mixed-endian concerns and per-slot control/status semantics; `mod_mem[IPACK_SPACE_COUNT]` is the key carrier-to-device address handoff.
