## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.c`
- Purpose: main PS3 Gelic Ethernet driver, bridging Linux `net_device`/NAPI/ethtool ops to PS3 LV1 hypervisor calls for DMA, interrupts, link state, VLAN tagging, WoL, and device probe/remove.
- Important symbols: `gelic_card_up/down()` manage shared card lifetime with `users`; `gelic_card_init_chain()/reset_chain()` build and recycle TX/RX descriptor rings; `gelic_descr_prepare_rx()/prepare_tx()` bind SKBs to DMA descriptors; `gelic_net_xmit()`, `gelic_net_poll()`, `gelic_card_interrupt()` are the core datapath/interrupt entry points.
- Dependencies: heavy use of PS3 firmware APIs (`lv1_net_*`, `ps3_*`), DMA mapping, NAPI/GRO, VLAN helpers, and shared definitions from `ps3_gelic_net.h`; wireless support is conditionally delegated to `ps3_gelic_wireless.c`.
- Integration role: probe allocates one `gelic_card`, initializes DMA descriptor memory, installs the IRQ status indicator/event port, registers the Ethernet netdev, and optionally adds the wireless child netdev; remove unwinds the same stack.
- Risks visible here: `gelic_net_poll_controller()` passes `netdev` to `gelic_card_interrupt()` even though the handler expects `struct gelic_card *`; `gelic_descr_set_tx_cmdstat()` leaves `dmac_cmd_status` unset for `CHECKSUM_PARTIAL` non-IPv4 packets; RX chain release unmaps with `descr->skb->len` although RX buffers were mapped at fixed frame size; probe error path calls `lv1_net_set_interrupt_status_indicator(bus_id(card), bus_id(card), ...)`, which looks inconsistent with every other `dev_id(card)` use; remove waits on `tx_timeout_task_counter` but no visible `wake_up()` is paired with the decrement.
- Study notes: the driver uses software-maintained circular lists whose hardware-visible linkage is selectively terminated with `next_descr_addr = 0`; VLAN handling is internal to the device, not Linux VLAN offload; queue flow control is driven by descriptor availability plus TX-completion interrupts.

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_net.h`
- Purpose: shared hardware/software contract for the PS3 Gelic Ethernet and wireless drivers.
- Important symbols/configuration: descriptor counts (`GELIC_NET_{RX,TX}_DESCRIPTORS`), MTU/frame limits, interrupt mask bits, DMA status enums, LV1 control codes, VLAN/PHY indices, and the packed hardware descriptor layout `struct gelic_hw_regs`.
- Core data structures: `struct gelic_descr` wraps one packed HW descriptor plus Linux links/SKB state; `struct gelic_descr_chain` tracks head/tail; `struct gelic_card` owns NAPI, IRQ state, VLAN state, TX/RX rings, timeout work, and the flexible-array descriptor storage.
- Dependencies: Linux net/DMA types, PS3 system bus device types, and inline helpers tying `net_device` private data to `gelic_card`/`gelic_port`.
- Integration role: this header is effectively the ABI between `ps3_gelic_net.c` and `ps3_gelic_wireless.c`; wireless reuses the same card, IRQ mask, descriptor engine, and common netdev helpers.
- Risks/study notes: many status fields are explicitly big-endian and packed, so endianness conversions are part of the ABI; the flexible-array `descr[]` plus alignment assumptions are enforced with `BUILD_BUG_ON`, which is central to the DMA layout.

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.c`
- Purpose: PS3 Gelic wireless extension layer, exposing the hypervisor “Eurus” WLAN command/event interface as a second `net_device` plus legacy Wireless Extensions ioctls.
- Important symbols: `gelic_eurus_sync_cmd()` serializes firmware commands through a workqueue and completion; `gelic_wl_start_scan()/scan_complete_event()` own BSS discovery; `gelic_wl_assoc_worker()/associate_bss()` implement scan-select-configure-associate; `gelic_wl_interrupt()` consumes wireless-specific interrupt bits from the shared Gelic IRQ path.
- Dependencies: shared Gelic core (`gelic_card_up/down`, common xmit/multicast/timeout ops), PS3 LV1 WLAN control calls, wireless extensions (`iw_handler`, scan/auth/encode ioctls), and security/IE parsing helpers defined locally.
- Integration role: `gelic_wl_driver_probe()` allocates/registers a wireless netdev only when firmware and VLAN configuration indicate wireless capability; it extends the shared IRQ mask so commands/events work even if the Ethernet interface is down.
- Risks visible here: command execution can block indefinitely on `wl->cmd_done_intr` if the completion interrupt is lost; `gelic_wl_set_encode()` contains an unreachable `if (!flags && index_specified)` branch inside `if (flags & IW_ENCODE_NOKEY)`; WPA/WPA2 selection depends on incomplete firmware scan metadata and contains several “default cipher” fallbacks; disconnect handling intentionally skips locking in one path, so association state is not uniformly synchronized.
- Study notes: scan results are cached in a reusable list with aging; IE handling has two modes, either synthesizing WPA/RSN IEs from compact firmware security bits or passing through parsed firmware IE blobs; association is entirely firmware-driven, with Linux mostly selecting parameters and waiting for completions/events.

## `sources/bpf-next/drivers/net/ethernet/toshiba/ps3_gelic_wireless.h`
- Purpose: protocol/state header for the wireless side of Gelic.
- Important symbols: LV1 wireless event codes, Eurus command IDs, packed config/result structs (`gelic_eurus_common_cfg`, `gelic_eurus_wep_cfg`, `gelic_eurus_wpa_cfg`, `gelic_eurus_scan_info`, `gelic_eurus_rssi_info`), and driver-local state enums for scan, cipher, WPA level, and association.
- Core state: `struct gelic_wl_info` owns scan cache, command/event workqueues, auth/cipher/PSK/WEP configuration, association state, and wireless statistics; `struct gelic_eurus_cmd` is the synchronous command wrapper.
- Dependencies: Linux Wireless Extensions types and the common Gelic card/port definitions from `ps3_gelic_net.h`.
- Integration role: this header defines the memory layout and state machine shared across wireless probe/open/interrupt/ioctl paths.
- Risks/study notes: most firmware-facing structs are packed and endian-sensitive; scan entries carry variable-length IE payloads; `wl_port()`/`port_wl()` depend on the private-data layout created in `gelic_wl_alloc()`, so that allocation shape is part of the implicit ABI.

## `sources/bpf-next/drivers/net/ethernet/toshiba/tc35815.c`
- Purpose: PCI driver for Toshiba TC35815-family 10/100 Ethernet MACs, with DMA descriptor rings, NAPI RX, MDIO/PHY integration, CAM-based multicast filtering, ethtool stats, and restart handling.
- Important symbols/configuration: hardware register/block definitions dominate the file; `struct tc35815_local` holds descriptor memory, TX/RX ring cursors, PHY state, restart work, and driver-private stats; module params `speed` and `duplex` constrain PHY advertising.
- Dependencies: PCI managed resource APIs, `phy_*`/`mdiobus_*`, legacy `net_device_stats`, coherent DMA for descriptor storage, and optional platform MAC-address fallback on TX49XX builds.
- Integration role: probe enables the PCI device, maps BAR1, resets the chip, reads/programs MAC address, registers the netdev, then brings up the MII bus and PHY; open/close own IRQ registration, queue allocation, NAPI, PHY start/stop, and chip init/reset.
- Risks visible here: TX DMA mappings in `tc35815_send_packet()` are not checked for `dma_mapping_error()`; several invariants rely on `BUG_ON()` even in non-debug builds, so descriptor corruption can crash the kernel; `tc35815_get_stats()` returns the old `net_device_stats` path; restart/reset logic is robust but fairly heavy-handed.
- Study notes: RX uses one free-buffer list plus a separate receive-FD arena rather than a simple skb ring; TX uses a circular list of single-buffer descriptors with explicit end-of-list restart semantics; promiscuous mode is intentionally delayed until link-up due to a documented hang workaround.

## `sources/bpf-next/drivers/net/ethernet/tundra/Kconfig`
- Purpose: build-time entry point for Tundra Ethernet support.
- Important configuration: `NET_VENDOR_TUNDRA` gates the vendor subtree and depends on `TSI108_BRIDGE`; `TSI108_ETH` is the actual tristate for the Tsi108 gigabit driver and builds module `tsi108_eth`.
- Integration role: this is the only visible config hook for the Tundra driver in the prompt.
- Study notes: the vendor menu is default-enabled, but the actual driver still depends on the bridge/platform symbol.

## `sources/bpf-next/drivers/net/ethernet/tundra/Makefile`
- Purpose: minimal build wiring for the Tundra subtree.
- Important configuration: `obj-$(CONFIG_TSI108_ETH) += tsi108_eth.o`.
- Integration role: ties the `TSI108_ETH` Kconfig symbol directly to the single driver object.
- Study notes: no split objects or helper libraries are visible here; all logic lives in `tsi108_eth.c`.

## `sources/bpf-next/drivers/net/ethernet/tundra/tsi108_eth.c`
- Purpose: platform-driver Ethernet implementation for the Tundra Tsi108 MAC, with separate TX/RX descriptor rings, NAPI RX, timer-based PHY polling, multicast hash filtering, and MII/ethtool support.
- Important symbols/configuration: `struct tsi108_prv_data` is the main state holder; ring sizes are fixed at 256 TX and 256 RX descriptors; `tsi108_open()/close()`, `tsi108_irq()`, `tsi108_poll()`, `tsi108_send_packet()`, `tsi108_check_phy()`, and `tsi108_init_one()` are the main lifecycle/data-path functions.
- Dependencies: platform data `hw_info`, register and descriptor definitions from `tsi108_eth.h` plus `asm/tsi108.h`, MII helper APIs (`mii_if_info`, `generic_mii_ioctl`, `mii_check_media`), platform IRQs, and DMA-coherent rings.
- Integration role: probe maps two MMIO regions (`regs`, `phyregs`), sets up MII accessors, resets the MAC/PHY, acquires/programs a MAC address, registers the netdev, and then runtime open allocates rings/IRQs and starts PHY polling plus RX/TX engines.
- Risks visible here: RX buffers are handed to hardware with `virt_to_phys()` instead of DMA mapping, which is unsafe on IOMMU/non-coherent systems; TX descriptors are DMA-mapped (`dma_map_single` / `skb_frag_dma_map`) but no matching unmap is visible on completion or close; `tsi108_set_mac()` validates the raw `sockaddr *` instead of the MAC payload; `tsi108_init_phy()` initializes `u32 i = 0` and then loops on `while (--i)`, which can underflow into a near-infinite timeout path if reset never clears.
- Study notes: link management is timer-driven because the hardware/PHY path lacks usable change interrupts; RX refill is decoupled from RX completion and can recover from low-memory shrinkage over time; stats handling is careful about hardware carry bits and maintains software “upper halves” for multiple counters.
