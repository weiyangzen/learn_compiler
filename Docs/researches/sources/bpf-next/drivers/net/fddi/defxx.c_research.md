# Research: sources/bpf-next/drivers/net/fddi/defxx.c

Source group: `group-002677-130f9b68627c`
Grouped report: `Docs/researches/groups/group-002677-130f9b68627c_research.md`

## `sources/bpf-next/drivers/net/fddi/defxx.c`
- Purpose: legacy DEC FDDI driver implementation for `DEFTA`/`DEFEA`/`DEFPA`, spanning TURBOchannel, EISA, and PCI buses with a shared PDQ-based runtime path.
- Important symbols/config: `DRV_*` version tags, `DYNAMIC_BUFFERS`, `SKBUFF_RX_COPYBREAK`, bus selectors `DFX_BUS_EISA/TC`, runtime I/O mode switch `bp->mmio` via `dfx_use_mmio`, and `dfx_netdev_ops`.
- Dependencies: Linux netdevice/FDDI APIs, DMA API, PCI/EISA/TC core, port/MMIO accessors, and the hardware/ABI definitions in `defxx.h`.
- Integration role: `dfx_register` allocates `alloc_fddidev`, reserves BARs, maps MMIO or uses port I/O, initializes DMA-visible descriptor/consumer/command blocks, registers the netdevice, and hooks bus-specific probe/remove wrappers plus module init/exit.
- Runtime structure: `dfx_open` requests IRQ and calls `dfx_adap_init`; RX/TX use PDQ descriptor rings (`dfx_rcv_init`, `dfx_rcv_queue_process`, `dfx_xmt_queue_pkt`, `dfx_xmt_done`); interrupts funnel through `dfx_interrupt` and `dfx_int_common`; control plane updates CAM and filters with DMA commands.
- Risks: descriptor/address fields are written as `u32` while host DMA addresses are `dma_addr_t`, so correctness depends on hardware/API constraints and careful bounce/64-bit handling; command/port operations rely on long `udelay` polling loops; `dfx_xmt_queue_pkt` returns `NETDEV_TX_BUSY` on DMA-map or ring pressure paths with subtle skb ownership assumptions; RX path mixes in-place handoff and copied delivery, so buffer lifetime and sync ordering are easy to get wrong.
- Study notes: trace the state machine `dfx_driver_init -> dfx_open -> dfx_adap_init`, then map how `cmd_req_reg/cmd_rsp_reg/rcv_xmt_reg` mirror hardware producer/consumer state; the bus-specific code matters mainly for resource discovery and interrupt masking.
