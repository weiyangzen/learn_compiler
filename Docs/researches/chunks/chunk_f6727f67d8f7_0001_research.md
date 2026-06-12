# Chunk Research: chunk_f6727f67d8f7_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/tg3.c`
Line range: 1-10168

## Scope

This chunk is the opening and main foundational body of the Broadcom Tigon3 Ethernet driver. It starts with includes, module metadata, constants, PCI ID tables, ethtool statistic/test string tables, and low-level register access helpers. It then defines most of the driver's core mechanics: APE/ASF management firmware coordination, interrupt control, MDIO/PHY access, copper and fiber link setup, power and NVRAM handling, firmware loading, PTP clock helpers, NAPI polling, TX/RX datapaths, ring allocation, reset/halt logic, multicast/RSS helpers, and the beginning of hardware reinitialization.

The requested range ends inside `tg3_reset_hw()` immediately after the Dell 5762 maximum-read-request-size workaround. The remainder of `tg3_reset_hw()` and all later open/close, ethtool, probe, suspend/resume, and PCI driver registration code are outside this chunk.

## APIs And Data Defined

- Driver identity and module data:
  - `DRV_MODULE_NAME`, `TG3_MAJ_NUM`, `TG3_MIN_NUM`, reset-kind constants, default message mask, MTU/ring/DMA size constants, firmware names, module author/description/license/firmware declarations, and `tg3_debug`.
  - `tg3_pci_tbl[]` enumerates supported Broadcom/Altima/SysKonnect/Apple/Fujitsu PCI device IDs plus `driver_data` flags for 10/100-only and 5705 10/100 variants.
  - `ethtool_stats_keys[]` and `ethtool_test_keys[]` define exported statistic and self-test labels used later by ethtool operations.
- Flag and register access API:
  - `_tg3_flag()`, `_tg3_flag_set()`, `_tg3_flag_clear()` and the `tg3_flag*` macros wrap `TG3_FLAG_*` bit operations on `tp->tg3_flags`.
  - `tg3_write32()`, `tg3_read32()`, APE read/write helpers, indirect register helpers, mailbox helpers, `tw32*`/`tr32*` macros, and `tg3_write_mem()`/`tg3_read_mem()` abstract normal MMIO, config-space indirect access, mailbox access, and NIC SRAM windows.
  - Several write paths encode hardware workarounds: posted-write flushing, 5906 mailbox offsets, duplicate TX mailbox writes, indirect mailbox special cases, SRAM access through PCI config space, and avoiding unsupported 5906 SRAM regions.
- APE/ASF and firmware coordination:
  - `tg3_ape_lock_init()`, `tg3_ape_lock()`, `tg3_ape_unlock()`, `tg3_ape_event_lock()`, `tg3_ape_send_event()`, `tg3_ape_driver_state_change()`, and `tg3_send_ape_heartbeat()` coordinate with the Application Processing Engine.
  - Under `CONFIG_TIGON3_HWMON`, `tg3_ape_wait_for_event()` and `tg3_ape_scratchpad_read()` provide scratchpad message reads through APE shared memory.
  - `tg3_generate_fw_event()`, `tg3_wait_for_event_ack()`, `tg3_ump_link_report()`, `tg3_stop_fw()`, and the `tg3_write_sig_*()` helpers implement legacy firmware/ASF mailbox handshakes.
- Interrupt and NAPI APIs:
  - `tg3_disable_ints()`, `tg3_enable_ints()`, `tg3_has_work()`, `tg3_int_reenable()`, `tg3_irq_sync()`, `tg3_irq_quiesce()`, `tg3_full_lock()`, and `tg3_full_unlock()` manage interrupt masking, status tags, and lock/IRQ synchronization.
  - ISR entry points in this range include `tg3_msi_1shot()`, `tg3_msi()`, `tg3_interrupt()`, `tg3_interrupt_tagged()`, `tg3_test_isr()`, and optional `tg3_poll_controller()`.
  - NAPI lifecycle and poll helpers include `tg3_poll()`, `tg3_poll_msix()`, `tg3_poll_work()`, `tg3_napi_init()`, `tg3_napi_enable()`, `tg3_napi_disable()`, `tg3_napi_fini()`, `tg3_netif_stop()`, and `tg3_netif_start()`.
- MDIO, PHY, link, and EEE APIs:
  - `__tg3_readphy()`, `tg3_readphy()`, `__tg3_writephy()`, `tg3_writephy()`, Clause 45 accessors, DSP/shadow/aux-control helpers, `tg3_bmcr_reset()`, and the phylib `tg3_mdio_read()`/`tg3_mdio_write()` callbacks form the PHY register access layer.
  - `tg3_mdio_init()`, `tg3_mdio_start()`, `tg3_mdio_fini()`, `tg3_phy_init()`, `tg3_phy_start()`, `tg3_phy_stop()`, and `tg3_phy_fini()` allocate/register the MDIO bus and attach/detach phylib devices.
  - Copper setup is handled by `tg3_setup_copper_phy()` plus helpers for autonegotiation, flow control, advertised capability pull/push, link-change reporting, APD, auto-MDIX, wirespeed, OTP PHY tuning, and chip-specific reset workarounds.
  - Fiber/SerDes setup is handled by `struct tg3_fiber_aneginfo`, `tg3_fiber_aneg_smachine()`, `fiber_autoneg()`, `tg3_setup_fiber_hw_autoneg()`, `tg3_setup_fiber_by_hand()`, `tg3_setup_fiber_phy()`, `tg3_setup_fiber_mii_phy()`, and `tg3_serdes_parallel_detect()`.
  - EEE support appears through `tg3_eee_pull_config()`, `tg3_phy_eee_adjust()`, `tg3_phy_eee_enable()`, `tg3_phy_eee_config_ok()`, and `tg3_setup_eee()`.
- Power, NVRAM, and firmware loading APIs:
  - Power helpers include `tg3_switch_clocks()`, `tg3_power_up()`, `tg3_power_down_prepare()`, `tg3_power_down()`, Vmain/Vaux GPIO switching helpers, auxiliary power coordination, and PHY power-down routines.
  - NVRAM helpers include `tg3_nvram_lock()`, `tg3_nvram_unlock()`, access-enable/disable helpers, EEPROM fallback read/write, command execution, logical/physical address translation, dword read, big-endian read, and buffered/unbuffered block write paths.
  - Firmware helpers include CPU pause/resume/halt, firmware fragment-length calculation, CPU firmware loading, 5701 A0 firmware fix loading, 57766 patch loading, and TSO firmware loading.
- PTP and timestamping APIs:
  - `tg3_get_ts_info()` reports timestamp capabilities.
  - `tg3_refclk_read()`, `tg3_refclk_write()`, `tg3_ptp_adjfine()`, `tg3_ptp_adjtime()`, `tg3_ptp_gettimex()`, `tg3_ptp_settime()`, `tg3_ptp_enable()`, `tg3_hwclock_to_timestamp()`, `tg3_read_tx_tstamp()`, `tg3_ptp_ts_aux_work()`, `tg3_ptp_init()`, `tg3_ptp_resume()`, and `tg3_ptp_fini()` implement the PHC-facing timecounter and TX/RX hardware timestamp paths.
- TX/RX datapath and rings:
  - TX completion and transmit paths are `tg3_tx()`, `tg3_tx_avail()`, `tg3_tx_frag_set()`, `tg3_tx_skb_unmap()`, `tigon3_dma_hwbug_workaround()`, `tg3_tso_bug()`, `__tg3_start_xmit()`, and `tg3_start_xmit()`.
  - RX buffer management and receive path are `tg3_frag_free()`, `tg3_rx_data_free()`, `tg3_alloc_rx_data()`, `tg3_recycle_rx()`, `tg3_rx()`, `tg3_rx_prodring_xfer()`, and `tg3_poll_link()`.
  - Ring and coherent-memory management are `tg3_rx_prodring_free()`, `tg3_rx_prodring_alloc()`, `tg3_rx_prodring_fini()`, `tg3_rx_prodring_init()`, `tg3_free_rings()`, `tg3_init_rings()`, `tg3_mem_tx_acquire/release()`, `tg3_mem_rx_acquire/release()`, `tg3_alloc_consistent()`, and `tg3_free_consistent()`.
- Reset, halt, and hardware programming:
  - `tg3_stop_block()`, `tg3_abort_hw()`, PCI state save/restore helpers, clock override/restore helpers, `tg3_chip_reset()`, `tg3_halt()`, and the visible first part of `tg3_reset_hw()` define the major reset path.
  - `tg3_set_mac_addr()`, `__tg3_set_one_mac_addr()`, `__tg3_set_mac_addr()`, `tg3_set_bdinfo()`, coalescing setup, RCB setup/disable helpers, `tg3_rings_reset()`, multicast filter helpers, RX mode setup, RSS indirection helpers, loopback helpers, feature fix/set helpers, and TX timeout/error recovery are also defined here.

## Control Flow

The low-level access layer is established first and is used by nearly every later operation. The driver chooses direct MMIO, flushed MMIO, indirect register access, mailbox access, or SRAM-window access through function pointers and flags initialized outside this chunk. Most control paths write through `tw32*()` and read through `tr32()` so chip-specific access behavior is centralized.

The firmware/management flow coordinates reset and link state with APE or legacy ASF firmware. Driver state transitions write host segment signatures and driver-state registers, then send an APE event if APE is enabled. Legacy ASF paths write NIC SRAM mailboxes, generate RX CPU events, and wait for acknowledgements. Periodic paths send heartbeats after enough jiffies have elapsed.

The MDIO flow disables MAC auto-polling before PHY transactions, optionally acquires an APE PHY lock, issues a MAC MI command, polls for `MI_COM_BUSY` to clear, restores auto-polling, and releases the lock. Phylib callers enter through `tg3_mdio_read()` and `tg3_mdio_write()` under `tp->lock`. Non-phylib setup flows call the same PHY helpers directly while holding the driver lock.

The link setup flow branches by PHY type:

- Copper uses `tg3_setup_copper_phy()`: clear MAC status, optionally force/reset PHY, apply chip-specific PHY workarounds, inspect BMSR/AUX status, validate or program autonegotiation, update flow control, adjust MAC mode and LED state, handle EEE, update CLKREQ workarounds, and report carrier changes.
- Native fiber uses `tg3_setup_fiber_phy()`: set MAC TBI mode, initialize BCM8002 if needed, run either hardware or software autonegotiation, clear MAC status-change bits, set active speed/duplex, update LEDs, and report changes.
- MII SerDes uses `tg3_setup_fiber_mii_phy()`: detect SGMII on 5719/5720, otherwise configure 1000X autonegotiation or forced mode, resolve local/remote advertisements, update flow control, MAC mode, and carrier.

The interrupt flow differs by interrupt mode. ISR handlers acknowledge or mask interrupts through mailboxes, prefetch status/ring data, check `tp->irq_sync`, and schedule NAPI. `tg3_poll()` handles legacy/shared/tagged status, error detection, link polling, TX completion, RX processing, and interrupt reenable. `tg3_poll_msix()` handles per-vector work and RSS refill coordination. Both pollers schedule the reset work item if TX recovery is needed.

The RX flow reads the hardware producer index from the status block, processes RX return descriptors until budget or no work remains, maps opaque cookies back to standard or jumbo producer rings, recycles or replaces buffers, builds SKBs, handles RX hardware timestamps, checksum status, VLAN tags, length validation, and GRO delivery. Producer-ring mailboxes are updated with ordering barriers; RSS uses vector 1 as a refill worker that transfers buffers from per-RX-queue rings into the hardware producer ring.

The TX flow selects the NAPI/TX ring from the SKB queue mapping, checks descriptor budget, prepares TSO/checksum/VLAN/timestamp flags, maps the linear head and fragments, emits one or more TX descriptors, works around DMA boundary/short-DMA/40-bit/TSO hardware bugs by GSO segmentation or SKB copying, updates queue accounting, stores `tx_prod`, and later rings the TX mailbox in `tg3_start_xmit()` unless batching via `netdev_xmit_more()`.

The reset/halt flow is layered. `tg3_halt()` stops firmware, writes pre-reset signatures, aborts hardware blocks, resets the chip, restores MAC addresses, writes post-reset signatures, and snapshots stats. `tg3_chip_reset()` saves PCI state, serializes with APE/GRC and IRQ handlers, asserts core reset, restores PCI state, polls firmware, restores base MAC mode, unlocks APE, restarts MDIO, restores clocks, and reprobes ASF configuration. `tg3_reset_hw()` starts the full hardware initialization sequence: disable interrupts, stop firmware, optionally abort existing hardware, pull link/EEE configuration for link-flap avoidance, set up EEE, optionally reset PHY, run chip reset, program PCIe/chip workarounds, initialize rings, program DMA/GRC modes, enable PTP time sync, and then continues outside this chunk.

## State And Data Effects

- `struct tg3` state is heavily mutated:
  - register access function pointers and cached control values such as `misc_host_ctrl`, `grc_local_ctrl`, `grc_mode`, `pci_clock_ctrl`, `dma_rwctrl`, `mi_mode`, `mac_mode`, `rx_mode`, `tx_mode`, and `coal_now`;
  - flags in `tp->tg3_flags` and `tp->phy_flags`;
  - link configuration and active link state in `tp->link_config`, `tp->link_up`, `tp->old_link`, `tp->serdes_counter`, and `netif_carrier`;
  - APE/ASF state such as `ape_hb`, `ape_hb_jiffies`, `last_event_jiffies`, and driver-state SRAM/APE registers;
  - PTP state including `ptp_adjust`, `pre_tx_ts`, `tx_tstamp_skb`, and `ptp_txts_retrycnt`;
  - NAPI/ring state including `tx_prod`, `tx_cons`, RX producer/consumer indexes, status tags, `rx_refill`, dropped counters, and status-block memory;
  - NVRAM state including `nvram_lock_cnt`, address translation settings, page size, and protected/access-enable state.
- Hardware state is programmed across PCI config space, BAR MMIO registers, APE registers, NIC SRAM, mailbox windows, PHY MDIO registers, NVRAM/EEPROM command/data registers, CPU scratch memory, DMA descriptor rings, status blocks, coalescing registers, MAC address filters, RSS indirection registers, and PTP clock/watchdog registers.
- DMA state is created and destroyed through coherent allocations for TX rings, RX return rings, producer rings, status blocks, and hardware stats, and streaming mappings for TX SKB data and RX packet buffers.
- Network stack-visible state is affected through queue stop/wake operations, NAPI add/enable/disable/delete, carrier on/off, GRO receive, TX completion accounting, SKB timestamping, VLAN acceleration, multicast/unicast filter programming, loopback feature changes, and TX timeout/reset scheduling.
- Several operations explicitly depend on memory ordering:
  - status-block producer indexes are ordered before descriptor/cookie reads with `rmb()`;
  - RX buffer descriptor/data updates are ordered before producer mailboxes with `wmb()` or `smp_wmb()`;
  - TX descriptor writes are ordered before TX producer updates and mailbox writes with `wmb()`;
  - TX consumer updates are ordered before queue wake checks with `smp_mb()`;
  - reset and IRQ quiesce state is published with barriers before synchronizing interrupts.

## Dependencies

- Local header dependency: `sources/linux/drivers/net/ethernet/broadcom/tg3.h` supplies the register offsets, descriptor formats, firmware header type, `struct tg3`, `struct tg3_napi`, `TG3_FLAGS`, chip/ASIC helpers such as `tg3_asic_rev()`, and most bit definitions used here.
- Linux networking core dependencies include `net_device`, NAPI, SKBs, GRO, TX queue APIs, multicast/unicast address iteration, VLAN acceleration, checksum/GSO helpers, netpoll, ethtool link-mode conversion, and timestamping structures.
- PCI and DMA dependencies include PCI config-space helpers, PCIe capability accessors, power-state APIs, MSI/MSI-X state, DMA coherent allocation, streaming DMA map/unmap/sync calls, and PCI error-state checks.
- PHY/MDIO dependencies include `mii_bus`, `phy_device`, phylib connect/start/stop/disconnect APIs, MII/MDIO constants, Broadcom PHY IDs and flags, Clause 45 EEE registers, and ethtool EEE/link-mode helpers.
- Firmware dependencies include requested firmware blobs declared at module scope (`tigon/tg3.bin`, `tigon/tg357766.bin`, `tigon/tg3_tso.bin`, `tigon/tg3_tso5.bin`) and firmware format definitions in `struct tg3_firmware_hdr`.
- PTP dependencies include `ptp_clock_info`, PHC registration handled outside this chunk, system timestamp helpers, `diff_by_scaled_ppm()`, `skb_tstamp_tx()`, and `ptp_schedule_worker()`.
- HWMON-dependent APE scratchpad reads are compiled only with `CONFIG_TIGON3_HWMON`; the actual sysfs hwmon exposure is outside this chunk.
- Functions declared but not defined in this chunk are immediate cross-chunk dependencies: `tg3_get_nstats()`, `tg3_get_estats()`, and later callers/continuations of `tg3_reset_hw()`.

## Risks And Invariants

- Locking invariants are critical. Many functions are annotated or commented as requiring `tp->lock`; reset paths deliberately drop/reacquire that lock while synchronizing IRQs. Calling these helpers without the expected lock can race with interrupt handlers, NAPI, phylib callbacks, reset work, or TX submission.
- APE/GRC/NVRAM lock ordering is delicate. `tg3_chip_reset()` intentionally does not call a matching `tg3_nvram_unlock()` because reset clears the hardware lock and it resets `tp->nvram_lock_cnt`. Changing this sequence can leave firmware or peer functions locked out.
- Register access method selection is part of correctness. Hardware flags such as `PCIX_TARGET_HWBUG`, `ICH_WORKAROUND`, `MBOX_WRITE_REORDER`, `TXD_MBOX_HWBUG`, `SRAM_USE_CONFIG`, and 5906-specific mailbox behavior alter whether reads are used to flush posted writes or whether indirect/config-space access is required.
- PHY setup has many chip revision and PHY-ID workarounds. Simplifying conditions around 5701/5703/5704/5705, 5717/5719/5720, 5761/5762, 57765/57766/57780, 5784/5785, 5906, FET PHYs, SerDes PHYs, and BCM8002 can regress link establishment, EEE, WOL, low-power behavior, or management firmware traffic.
- RX ring ownership is asymmetric by design: host-owned producer descriptors and NIC-owned return descriptors are separate. The opaque cookie, ring masks, producer indexes, and memory barriers must remain consistent or RX can reuse active DMA buffers, leak buffers, or hand corrupted SKBs to the stack.
- TX descriptors may be split for hardware DMA limits and bug workarounds. `fragmented` markers, descriptor budget accounting, DMA unmap ordering, queue stop/wake barriers, and mailbox notification batching must stay in sync or TX completions can walk the ring incorrectly.
- Timestamping state permits only one pending TX hardware timestamp. `pre_tx_ts`, `tx_tstamp_skb`, and `ptp_txts_retrycnt` must be serialized by `tg3_full_lock()` and completion/aux-work handling to avoid leaking or double-consuming SKBs.
- Reset paths interact with PCI config state, MSI enable state, memory enable bits, APE access bits, and interrupt sharing. The `CHIP_RESETTING` flag and status-block clearing prevent IRQ handlers from touching inaccessible registers during reset.
- NVRAM writes require page alignment, write-enable/write-disable command sequences, address translation for certain Atmel devices, and endian conversions. Mistakes here can corrupt firmware/configuration storage.
- Power-down/WOL paths intentionally preserve or reduce PHY advertisements based on ASF, APE, WOL speed, link-flap avoidance, and `KEEP_LINK_ON_PWRDN`. Incorrect changes can break wake-on-LAN or management side-band traffic.
- The line range ends mid-function. Any local analysis of `tg3_reset_hw()` is incomplete after line 10168, so invariants involving later block enables, MAC/RX/TX mode programming, firmware loading, coalescing, interrupt setup, and final return paths must be verified in the next chunk.

## Unresolved Cross-Chunk References

- `tg3_reset_hw()` continues after line 10168. The next chunk must cover timer prescaler setup, buffer manager programming, RX/TX block enables, descriptor control blocks, RDMAC/WDMAC/MAC/HOSTCC setup, PHY setup call sites, firmware loading, interrupt/coalescing finalization, and the function's final error handling/return.
- `tg3_init_hw()`, `tg3_restart_hw()`, `tg3_reset_task()`, `tg3_start()`, `tg3_stop()`, `tg3_open()`, `tg3_close()`, probe/remove, suspend/resume, shutdown, and PCI error handlers are outside this chunk; they are the main callers that determine when the reset, ring, interrupt, and power helpers run.
- `tg3_get_nstats()` and `tg3_get_estats()` are forward-declared here and used by `tg3_halt()`, but their definitions and exact stats accumulation behavior are outside the chunk.
- Ettool operations, self-tests, EEPROM user APIs, coalescing setters/getters, EEE setters/getters, channel/RSS configuration APIs, and netdev ops table definitions are outside this chunk even though many helpers they call are defined here.
- Device probing and invariant discovery are outside this chunk. Values such as `tp->tg3_flags`, `tp->phy_flags`, `tp->irq_cnt`, `tp->txq_cnt`, `tp->rxq_cnt`, `tp->dma_limit`, `tp->rx_pending`, `tp->fw`, `tp->fw_len`, `tp->bufmgr_config`, and access function pointers are mostly established later.
- PTP clock registration is not visible here. This chunk defines PTP callbacks and init/fini helpers, but the code that registers `tp->ptp_clock` and enables RX/TX timestamp controls is outside the range.
- HWMON sysfs integration is outside this chunk. The APE scratchpad read helper is present, but temperature attribute creation and teardown are later.
- The final `pci_driver` structure and module entry/exit binding are outside this chunk; the complete external driver API surface cannot be confirmed from this range alone.
