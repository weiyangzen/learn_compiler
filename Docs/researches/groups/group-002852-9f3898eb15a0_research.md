## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mac.c`
- Purpose: generic mac80211-facing control layer for rt2x00 devices. It translates mac80211 callbacks into rt2x00 queue, radio, interface, crypto, antenna, scan, and beacon operations.
- Important symbols: `rt2x00mac_tx_rts_cts()` synthesizes software RTS/CTS-to-self frames when hardware lacks `set_rts_threshold()`. `rt2x00mac_tx()` selects queues, enforces presence/state checks, handles ATIM routing, and writes frames through `rt2x00queue_write_tx_frame()`. The rest of the file is the callback surface for start/stop, interface add/remove, config/filter, TIM updates, key programming, BSS changes, queue params, rfkill, flush, and antenna state.
- Dependencies: heavily coupled to mac80211 types/APIs (`ieee80211_hw`, `ieee80211_vif`, TX flags/rates, beacon helpers, workqueue helpers) and rt2x00 core helpers (`rt2x00lib_*`, `rt2x00queue_*`, crypto helpers, capability flags, device state bits).
- Integration role: this is the reusable MAC shim that device-specific drivers like `rt61pci` register in their `ieee80211_ops`. It centralizes policy that would otherwise be duplicated across PCI/USB chip drivers.
- Risks: many paths silently free TX SKBs on state/queue failures, so correctness depends on queue backpressure and accurate `DEVICE_STATE_*` bits. Beacon/interface counters (`intf_ap_count`, `intf_sta_count`, `intf_beaconing`, `intf_associated`) are manually maintained and must stay consistent with callback ordering. Hardware crypto support is intentionally limited: MFP, IBSS group keys, and USB TKIP are rejected. Antenna handling uses `3` as diversity sentinel and maps it differently for software vs hardware diversity.
- Study notes: `bss_info_changed()` is the highest-value function to trace for runtime behavior because it ties association, beaconing, BSSID changes, and ERP reconfiguration together. `set_tim()` only marks beacon updates and queues `intf_work`; actual beacon rewriting happens elsewhere.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.c`
- Purpose: transport-neutral MMIO support for rt2x00 PCI/SoC-style devices: busy-wait register access, RX completion handling, descriptor DMA allocation, and IRQ registration.
- Important symbols: `rt2x00mmio_regbusy_read()` polls a register field until its busy bit clears. `rt2x00mmio_rxdone()` drains RX entries, attaches descriptor metadata to the skb descriptor, and hands frames to `rt2x00lib_rxdone()`. `rt2x00mmio_initialize()`/`uninitialize()` allocate per-queue coherent descriptor memory and register/free the shared IRQ handler.
- Dependencies: Linux MMIO/DMA/IRQ APIs plus rt2x00 queue and lib callbacks, especially `ops->lib->get_entry_state`, `irq_handler`, `dmastart`, `dmadone`, and `rxdone`.
- Integration role: used by MMIO-backed device drivers such as `rt61pci` as their common low-level transport implementation.
- Risks: `rt2x00mmio_rxdone()` caps one pass at 15 processed frames (`max_rx` starts at 16 and pre-decrements), so heavy RX depends on repeated scheduling by the caller. `rt2x00mmio_flush_queue()` ignores `drop` and only waits, so real flushing semantics depend on higher layers or hardware completion. `regbusy_read()` returns boolean-style `1/0`, not errno-style codes.
- Study notes: coherent descriptor memory is allocated once per queue, then each `queue_entry_priv_mmio` gets a pointer/DMA offset into that block. This layout is what device-specific descriptor writers later consume.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.h`
- Purpose: inline MMIO register accessors plus the MMIO-private queue entry definition and public prototypes for MMIO helpers.
- Important symbols: `rt2x00mmio_register_read/write()`, multi-read/multi-write helpers, `struct queue_entry_priv_mmio { __le32 *desc; dma_addr_t desc_dma; }`, and exported transport hooks `rt2x00mmio_regbusy_read()`, `rt2x00mmio_rxdone()`, `rt2x00mmio_flush_queue()`, `rt2x00mmio_initialize()`, `rt2x00mmio_uninitialize()`.
- Dependencies: `linux/io.h` and the rt2x00 core types declared elsewhere.
- Integration role: this header is the ABI between the generic queue/core code and MMIO-backed chip drivers that fill/read hardware descriptors.
- Risks: `rt2x00mmio_register_multiwrite()` uses `__iowrite32_copy(..., length >> 2)`, so callers must provide 32-bit aligned lengths. The busy-read API is documented as FALSE/TRUE style, matching the implementation’s non-errno convention.
- Study notes: this file is intentionally small because most policy lives in `rt2x00mmio.c` or device-specific code; the main thing to remember is that descriptors live out-of-line in coherent DMA memory, unlike some USB/beacon paths.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.c`
- Purpose: generic PCI probe/remove/suspend/resume wrapper for rt2x00 PCI-family drivers.
- Important symbols: `rt2x00pci_probe()` enables the device, requests BARs, sets DMA/master/MWI, allocates `ieee80211_hw`, selects PCI vs PCIe interface type, maps BAR0, allocates EEPROM/RF shadow storage, records the PCI device ID in `chip.rt`, and calls `rt2x00lib_probe_dev()`. `rt2x00pci_remove()` and PM callbacks delegate teardown/suspend/resume to the common library.
- Dependencies: Linux PCI/DMA APIs, mac80211 `ieee80211_alloc_hw()`, and rt2x00 library/device ops.
- Integration role: chip drivers provide `struct rt2x00_ops`; this file provides the common PCI lifecycle wrapper so each driver only needs its device table and ops.
- Risks: DMA is restricted to 32-bit mask only. BAR mapping, EEPROM allocation, and RF allocation are all all-or-nothing; partial failures unwind via `rt2x00pci_free_reg()`. Probe stores `PCI_DEVICE_ID` into `chip.rt` for later device-specific EEPROM behavior, which is a subtle side-channel dependency.
- Study notes: the separation is clean: transport/lifecycle here, descriptor/MMIO transport in `rt2x00mmio.*`, and chip logic in files like `rt61pci.c`.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00pci.h`
- Purpose: minimal public header for the generic PCI wrapper.
- Important symbols: `rt2x00pci_probe()`, `rt2x00pci_remove()`, and exported PM ops `rt2x00pci_pm_ops`.
- Dependencies: `linux/io.h`, `linux/pci.h`, and rt2x00 core declarations pulled transitively.
- Integration role: included by PCI chip drivers so they can forward `.probe`, `.remove`, and `.driver.pm` to the generic transport wrapper.
- Risks: none in the header itself; it is a thin declaration surface.
- Study notes: this header matters mainly because device drivers like `rt61pci` are intentionally tiny at the module-registration layer and rely on this shared wrapper.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.c`
- Purpose: shared queue engine for RX/TX/beacon handling, skb/DMA preparation, TX descriptor synthesis, queue state transitions, and queue memory allocation.
- Important symbols: `rt2x00queue_alloc_rxskb()` reserves descriptor/crypto headroom and optionally DMA-maps RX skbs. `rt2x00queue_create_tx_descriptor()` and helpers derive retry/ACK/burst/rate/HT/PLCP/crypto/sequence metadata from mac80211 state. `rt2x00queue_write_tx_frame()` is the central TX enqueue path. `rt2x00queue_update_beacon()`/`clear_beacon()` manage beacon queue entries. The rest of the file handles queue iteration, index maintenance, pause/unpause/start/stop/flush, and queue allocation/initialization.
- Dependencies: rt2x00lib, rt2x00 crypto helpers, mac80211 SKB control block semantics, Linux DMA/skbuff APIs, and driver callbacks in `ops->lib` and `ops->queue_init`.
- Integration role: this is the core state machine used by both USB and MMIO transports. Device drivers plug in queue sizes, descriptor writers, kick/flush/start/stop hooks, and entry-clearing logic.
- Risks: the software sequence-number path explicitly documents correctness issues for beacons and devices that cannot toggle seq generation per-frame. TX enqueue mutates skb layout for IV stripping, alignment, and L2 padding, so descriptor code must agree on exact framing. Queue full/threshold logic depends on lock discipline between `tx_lock`, `index_lock`, and TX-done paths. BAR tracking allocates at `GFP_ATOMIC`; allocation failure degrades status tracking rather than dropping the frame.
- Study notes: follow `rt2x00queue_write_tx_frame()` to understand end-to-end TX ownership transfer. For lifecycle, `allocate()` builds queue objects, `initialize()` allocates entries/skbs, and transport-specific initialize functions then attach DMA or URBs.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00queue.h`
- Purpose: queue ABI/header for rt2x00. It defines frame sizes, queue IDs, per-skb descriptor metadata, RX/TX descriptor summaries, queue entry/queue structures, traversal macros, and descriptor endian helpers.
- Important symbols: `enum data_queue_qid`, `struct skb_frame_desc`, `struct rxdone_entry_desc`, `struct txdone_entry_desc`, `struct txentry_desc`, `struct queue_entry`, `struct data_queue`, queue traversal macros (`queue_for_each`, `tx_queue_for_each`, `rt2x00queue_for_each_entry`), and inline helpers for empty/full/available/threshold checks and descriptor word reads/writes.
- Dependencies: Linux prefetch, DMA and mac80211-related types defined through broader rt2x00 includes.
- Integration role: this header is the main contract shared by generic queue code, transport code, and chip drivers. Descriptor writers/readers and TX/RX completion code all consume these structures.
- Risks: `struct skb_frame_desc` must fit inside `IEEE80211_TX_INFO_DRIVER_DATA_SIZE`; the build-time assertion protects this ABI. Several enum values are effectively hardware-facing (`QID_*`, cipher/rate flags, descriptor flags), so changing them would be invasive. Queue length/count/index fields are only safe when updated with the expected locks.
- Study notes: `skb_frame_desc` is especially important because it is the handoff object between mac80211 skb state, generic queue logic, DMA mapping, and device-specific descriptor code.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00reg.h`
- Purpose: shared register-field utilities and common device enums for crypto state, antenna values, LED mode, TSF sync, device power state, IFS/TXOP, ciphers, modulation, and firmware validation.
- Important symbols: `struct rt2x00_field{8,16,32}`, `FIELD8/16/32()` compile-time field constructors, `rt2x00_set_field*()` and `rt2x00_get_field*()` access macros, plus common enums like `enum dev_state`, `enum antenna`, `enum cipher`, and `enum rate_modulation`.
- Dependencies: generic kernel type/build macros expected from the rt2x00 include stack.
- Integration role: this header is the bitfield language used throughout device drivers like `rt61pci.c` and the transport helpers.
- Risks: the field macros require constant contiguous masks; misuse triggers compile-time failures via `BUILD_BUG_ON`. The helper semantics assume little runtime checking, so correctness depends on register definition quality.
- Study notes: if register-manipulation code looks opaque elsewhere, this header explains the pattern: construct a field descriptor once, then use typed set/get macros for endian-safe masked updates.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.c`
- Purpose: generic USB transport for rt2x00 devices: vendor control requests, synchronous/asynchronous register access, URB-based TX/RX queue kicking, queue flushing/watchdog, endpoint discovery, and USB probe/disconnect.
- Important symbols: `rt2x00usb_vendor_request*()` implement control transfers with retry/error heuristics. `rt2x00usb_register_read_async()` submits anchored control URBs with a callback-driven rearm option. `rt2x00usb_kick_queue()` dispatches TX or RX URBs over queue entries. `rt2x00usb_flush_queue()` and `rt2x00usb_watchdog()` recover from stuck communication. `rt2x00usb_initialize()` finds endpoints and allocates per-entry URBs; `rt2x00usb_probe()` wires the transport into `rt2x00lib_probe_dev()`.
- Dependencies: Linux USB core, workqueues, timers, `kfifo`, rt2x00 queue/lib helpers, and USB-private queue entry structs from `rt2x00usb.h`.
- Integration role: this file is the shared transport backend for USB rt2x00 chip drivers; device-specific drivers supply queue sizing, register definitions, and status handling.
- Risks: error handling eventually clears `DEVICE_STATE_PRESENT` after repeated protocol failures, which is aggressive but intentional. TX completion often reports `TXDONE_UNKNOWN` because USB transport completion only proves upload, not air success. `rt2x00usb_work_rxdone()` assigns `skbdesc->desc` to a stack buffer `rxd[32]`; this is safe only if downstream RX processing consumes it synchronously. Endpoint fallback copies one TX endpoint to remaining queues when hardware exposes fewer bulk-out endpoints.
- Study notes: follow `rt2x00usb_interrupt_txdone()` and `rt2x00usb_work_txdone()` together; USB transport splits “URB completed” from “report status upward”. Also note the explicit anchored-URB cleanup in uninitialize/probe unwind paths.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00usb.h`
- Purpose: public USB transport header defining vendor request constants, inline register/eeprom helpers, USB queue-entry private structs, and exported transport APIs.
- Important symbols: request/timeout constants (`REGISTER_TIMEOUT`, `CSR_CACHE_SIZE`, `USB_*` enums), synchronous wrappers such as `rt2x00usb_register_read/write()` and `rt2x00usb_vendor_request_sw()`, async read prototype, `struct queue_entry_priv_usb`, and `struct queue_entry_priv_usb_bcn` for beacon guardian support.
- Dependencies: `linux/usb.h` and rt2x00 core types.
- Integration role: this header is the API surface used by USB chip drivers and the generic queue/core code to perform register I/O and manage per-entry URBs.
- Risks: the comments explicitly require buffers passed to raw `rt2x00usb_vendor_request()` to be `kmalloc`-allocated; the buffered helpers exist to avoid that trap. Locking requirements matter: `rt2x00usb_vendor_req_buff_lock()` must only be called while `csr_mutex` is held.
- Study notes: the inline helpers encode the transport model: USB “register access” is really vendor control messaging, not MMIO, so latency, retry, and buffer ownership rules differ sharply from `rt2x00mmio.h`.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt61pci.c`
- Purpose: full device driver for RT2561/RT2561s/RT2661 PCI hardware, built on the rt2x00 framework. It implements register access, EEPROM/firmware init, RF/BBP programming, queue/interrupt handling, rate/power/antenna config, crypto hooks, RX/TX descriptor translation, and module registration.
- Important symbols: indirect-access helpers `rt61pci_bbp_read/write()`, `rt61pci_rf_write()`, `rt61pci_mcu_request()`, and EEPROM register callbacks. Runtime control is centered on `rt61pci_config*()`, `rt61pci_set_device_state()`, queue hooks (`start/kick/stop`, descriptor writers, beacon handlers), RX/TX completion (`rt61pci_fill_rxdone()`, `rt61pci_txdone()`), and interrupt/tasklet handlers. Probe/setup is split across EEPROM validation/init, firmware check/load, queue/register/BBP init, HW mode probing, and the `rt61pci_ops`/`rt61pci_mac80211_ops` tables.
- Dependencies: generic rt2x00 core, MMIO transport, PCI wrapper, EEPROM 93cx6 helpers, mac80211, and many chip-specific register/EEPROM macros from `rt61pci.h` and related headers not shown here.
- Integration role: this file is the concrete implementation plugged into the generic layers from the other files. It supplies nearly every `rt2x00lib_ops` callback and the device’s `ieee80211_ops`.
- Risks: the driver relies on many hardware-specific magic values, busy waits, and ordered register sequences, so small changes can break bring-up. Shared-key hardware crypto is deliberately disabled; only pairwise keys are programmed, and IV generation is delegated in a nonstandard way (`GENERATE_IV` plus descriptor-provided IV). Firmware loading is rigid: exactly 8192 bytes with a CRC-ITU-T trailer. TX status recovery can detect missed FIFO reports and degrades them to unknown/failure, which is robust but lossy.
- Study notes: the file is easiest to understand by layers: transport/register access, config/tuning, queue/descriptor mechanics, interrupt flow, then probe/setup. The ops tables near the end are the roadmap for which functions matter to the wider framework.
