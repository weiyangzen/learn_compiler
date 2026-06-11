# Research: sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl2.h

Source group: `group-002398-15ef66195ca1`
Grouped report: `Docs/researches/groups/group-002398-15ef66195ca1_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atlx/atl2.h`
- Purpose: driver-private header for `atl2`, combining MMIO access macros, hardware register definitions, descriptor layouts, adapter/hardware structs, and forward declarations.
- Important symbols/configuration: `ATL2_{READ,WRITE}_REG*` macros abstract MMIO; `struct tx_pkt_header`, `struct tx_pkt_status`, `struct rx_pkt_status`, and `struct rx_desc` define the DMA-visible formats; `struct atl2_hw` carries hardware state/config; `struct atl2_adapter` is the per-netdev software state with timers, work items, DMA regions, and ring pointers.
- Dependencies: includes Linux PCI/netdevice primitives and the shared `atlx.h` constants. Most of `atl2.c` is built directly on the register offsets and bit definitions here.
- Integration role: this header is the contract between the `atl2.c` driver logic and the hardware/ABI surface. It defines the memory/register layout that the implementation assumes for DMA descriptors, MMIO programming, and PHY/EEPROM access.
- Risks: the descriptor structs use packed bitfields without explicit endianness handling, while the file itself already notes they should be replaced by mask/shift helpers. The nested include-guard pattern (`_ATL2_H_`, `_ATL2_HW_H_`, `_ATL2_OSDEP_H_`) is legacy and awkward. Several comments and units are inconsistent or stale.
- Study notes: the adapter keeps host-owned and NIC-owned indices separately (`txd_write_ptr` vs `txd_read_ptr`, `txs_next_clear` vs `txs_write_ptr`), which explains much of the transmit bookkeeping in `atl2.c`. `rxd_ring_size` is a count of 1536-byte buffers, not bytes.
