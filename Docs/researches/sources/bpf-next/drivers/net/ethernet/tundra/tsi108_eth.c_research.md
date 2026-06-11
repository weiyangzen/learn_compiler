# Research: sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.c

Source group: `group-002671-6a699aae842a`
Grouped report: `Docs/researches/groups/group-002671-6a699aae842a_research.md`

## `sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.c`
- Purpose: platform-driver Ethernet implementation for the Tundra Tsi108 MAC, with separate TX/RX descriptor rings, NAPI RX, timer-based PHY polling, multicast hash filtering, and MII/ethtool support.
- Important symbols/configuration: `struct tsi108_prv_data` is the main state holder; ring sizes are fixed at 256 TX and 256 RX descriptors; `tsi108_open()/close()`, `tsi108_irq()`, `tsi108_poll()`, `tsi108_send_packet()`, `tsi108_check_phy()`, and `tsi108_init_one()` are the main lifecycle/data-path functions.
- Dependencies: platform data `hw_info`, register and descriptor definitions from `tsi108_eth.h` plus `asm/tsi108.h`, MII helper APIs (`mii_if_info`, `generic_mii_ioctl`, `mii_check_media`), platform IRQs, and DMA-coherent rings.
- Integration role: probe maps two MMIO regions (`regs`, `phyregs`), sets up MII accessors, resets the MAC/PHY, acquires/programs a MAC address, registers the netdev, and then runtime open allocates rings/IRQs and starts PHY polling plus RX/TX engines.
- Risks visible here: RX buffers are handed to hardware with `virt_to_phys()` instead of DMA mapping, which is unsafe on IOMMU/non-coherent systems; TX descriptors are DMA-mapped (`dma_map_single` / `skb_frag_dma_map`) but no matching unmap is visible on completion or close; `tsi108_set_mac()` validates the raw `sockaddr *` instead of the MAC payload; `tsi108_init_phy()` initializes `u32 i = 0` and then loops on `while (--i)`, which can underflow into a near-infinite timeout path if reset never clears.
- Study notes: link management is timer-driven because the hardware/PHY path lacks usable change interrupts; RX refill is decoupled from RX completion and can recover from low-memory shrinkage over time; stats handling is careful about hardware carry bits and maintains software “upper halves” for multiple counters.
