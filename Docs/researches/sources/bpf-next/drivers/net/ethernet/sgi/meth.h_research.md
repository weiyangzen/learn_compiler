# Research: sources/bpf-next/drivers/net/ethernet/sgi/meth.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sgi/meth.h`
- Purpose: hardware-facing constants and packet/ring structure layouts for the SGI MACE Ethernet driver.
- Important symbols: `tx_packet`, `tx_packet_hdr`, `tx_cat_ptr`, `rx_status_vector`, `rx_packet`, ring-size constants, MAC/DMA/interrupt bit definitions, PHY IDs, and helper macro `ADVANCE_RX_PTR`.
- Dependencies: consumed directly by `meth.c`.
- Integration role: encodes the on-ring format and register bit ABI between driver and hardware.
- Risks: heavy use of C bitfields/unions for hardware layout can be compiler/endianness sensitive; the code assumes the target platform/compiler matches the hardware definition.
- Study notes: comments are valuable here because many fields are only partially understood by the driver author; keep them when tracing descriptor construction.
