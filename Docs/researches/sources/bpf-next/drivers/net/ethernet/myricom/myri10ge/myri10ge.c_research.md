# Research: sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge.c`
- Purpose: Full PCI Ethernet driver for Myri-10G cards, covering firmware selection/loading/adoption, command transport, queue/ring allocation, IRQ/NAPI handling, TX/RX datapath, ethtool, watchdog-based recovery, multicast/promisc control, suspend/resume, and optional DCA/RSS support.
- Important symbols/configuration: `struct myri10ge_priv` and `struct myri10ge_slice_state` hold per-device/per-queue state; firmware/module parameters control image choice, MSI/MSI-X, ECRC probing, queue count, MTU, watchdog, RSS hash, DCA, and interrupt coalescing; `myri10ge_send_cmd()` is the generic SRAM command doorbell; `myri10ge_load_firmware()` and `myri10ge_select_firmware()` choose aligned vs unaligned firmware based on PCIe completion behavior; `myri10ge_open()/close()` perform reset, ring setup, stats DMA programming, MTU/buffer configuration, and link up/down; `myri10ge_xmit()` and `myri10ge_rx_done()` implement the data path.
- Dependencies: Heavy reliance on firmware ABI from `myri10ge_mcp.h` and SRAM header format from `myri10ge_mcp_gen_header.h`; uses PCI, DMA API, NAPI, ethtool, firmware loader, optional DCA, and a large command set exported by onboard firmware.
- Integration role: This is both hardware driver and firmware client. Much of the NIC behavior is firmware-defined; host code mainly allocates buffers, describes DMA rings, and reacts to firmware interrupt/stat blocks.
- Risks: The file is complex and highly stateful. Recovery paths mix firmware reload, PCI config restoration, queue teardown, and workqueue/timer logic. TX descriptor packing is performance-sensitive and handles boundary splitting, checksum, and TSO manually. Firmware compatibility is strict (`1.4.x` only), and “adopt running firmware” has special-case bugs/workarounds.
- Study notes: Read in layers: 1) firmware transport/loading, 2) slice/ring allocation, 3) TX/RX fast paths, 4) watchdog/recovery. The aligned-vs-unaligned PCIe completion logic is a defining design constraint.
