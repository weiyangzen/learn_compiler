## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800lib.h`
- Purpose: common RT2800-family interface header, defining per-device private state, bus-specific ops indirection, and the public entry points implemented across PCI/MMIO, USB, and SoC variants.
- Important symbols: `WCID_START/WCID_END/STA_IDS_SIZE` encode usable hardware WCID space; `struct rt2800_drv_data` stores calibration state, TBTT skew workaround state, A-MPDU factors, and WCID-to-STA mapping; `struct rt2800_ops` abstracts register, EEPROM, firmware, TXWI, and DMA-done handling.
- Dependencies: tightly coupled to `struct rt2x00_dev`, queue types, mac80211 types (`ieee80211_sta`, `ieee80211_hw`, keys, survey, AMPDU params), and lower-level RT2800 implementation in `rt2800.h/.c`.
- Integration role: bus drivers populate `rt2800_ops`; generic RT2800 code calls the inline wrappers here so shared logic does not care whether transport is MMIO or USB.
- Risks: WCID range comments imply hardware/beacon-buffer aliasing; wrong index use can corrupt key/STA mapping. Indirect ops assume `rt2x00dev->ops->drv` is valid and correctly typed.
- Study notes: this file is the best map of the RT2800 feature surface; follow declarations like `rt2800_write_tx_data`, `rt2800_process_rxwi`, and `rt2800_enable_radio` into shared implementation to understand the actual MAC/PHY programming.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.c`
- Purpose: MMIO transport implementation for RT2800 queue, descriptor, interrupt, and radio bring-up paths shared by PCI and SoC frontends.
- Important symbols: `rt2800mmio_get_dma_done`, `rt2800mmio_write_tx_desc`, `rt2800mmio_fill_rxdone`, `rt2800mmio_interrupt`, `rt2800mmio_toggle_irq`, queue start/stop/kick/flush/init helpers, and MMIO-specific TX status timeout/work handling.
- Dependencies: uses MMIO register accessors from `rt2x00mmio.h`, descriptor bitfields from `rt2800mmio.h`, shared RT2800 logic (`rt2800_txdone`, `rt2800_process_rxwi`, `rt2800_enable_radio`), and generic queue/tasklet/workqueue primitives from `rt2x00`.
- Integration role: implements the bus-neutral services referenced by `rt2800_ops` and `rt2x00lib_ops` in `rt2800pci.c` and `rt2800soc.c`; central bridge between generic queue logic and hardware rings/registers.
- Risks: interrupt masking/unmasking is lock-sensitive; TX status handling splits work between ISR, FIFO, tasklet, timer, and workqueue, so ordering bugs can lose completions. `rt2800mmio_tbtt_tasklet` contains a hardware-timer skew workaround that is easy to break if beacon timing is refactored.
- Study notes: descriptor programming shows the MMIO TX data layout assumption: buffer 0 holds TXWI only, buffer 1 holds 802.11 header/payload. Queue init and `init_queues` are the best entry points for ring layout.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.h`
- Purpose: MMIO-specific register-offset helpers, TX/RX descriptor sizes, descriptor field definitions, and function prototypes.
- Important symbols: `TX_BASE_PTR/TX_MAX_CNT/TX_CTX_IDX/TX_DTX_IDX` queue-register macros; `TXD_DESC_SIZE`, `RXD_DESC_SIZE`; `TXD_W*` and `RXD_W*` field masks describing on-wire/in-memory DMA descriptor format.
- Dependencies: relies on `FIELD32()` machinery from shared register headers and on queue/IRQ types from the RT2X00 core.
- Integration role: consumed by `rt2800mmio.c` to assemble and decode descriptors and to compute per-queue register blocks.
- Risks: these constants are ABI-like for the device DMA engine; any bitfield mistake silently corrupts TX/RX processing. `QSEL` comments matter because the driver hardcodes `2` for EDCA in TX descriptors.
- Study notes: compare these RX descriptor bits with USB’s `rt2800usb.h`; they are similar semantically but not layout-compatible.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.c`
- Purpose: PCI/PCIe frontend that binds RT2800 shared/MMIO logic into a concrete Linux PCI driver.
- Important symbols: module param `nohwcrypt`; EEPROM read path via `eeprom_93cx6`; MCU mailbox polling in `rt2800pci_mcu_status`; firmware selection/write helpers; `rt2800pci_set_device_state`; large `pci_device_id` table; `rt2800pci_ops`/`rt2800pci_rt2x00_ops`/`rt2800pci_rt2800_ops`.
- Dependencies: PCI core, 93cx6 EEPROM helper, MMIO transport helpers, generic RT2800 shared logic, and mac80211 callbacks.
- Integration role: defines the RT2800 PCI personality by wiring shared core hooks, then exposes it through `module_pci_driver`.
- Risks: MCU handshakes are synchronous polling loops with fixed retry count; failures are logged but state progression continues in some paths. EEPROM source selection prefers NVMEM, then efuse, then serial EEPROM, so platform provisioning errors may manifest as subtle configuration issues.
- Study notes: the three ops tables are the architectural seam: `ieee80211_ops` for mac80211, `rt2x00lib_ops` for generic core, `rt2800_ops` for RT2800 shared code.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800pci.h`
- Purpose: minimal PCI-specific constants for firmware naming and firmware upload base address.
- Important symbols: `FIRMWARE_RT2860`, `FIRMWARE_RT3290`, `FIRMWARE_IMAGE_BASE`.
- Dependencies: used by `rt2800pci.c` firmware selection and upload logic.
- Integration role: isolates small PCI-only hardware constants from the generic/shared headers.
- Risks: wrong `FIRMWARE_IMAGE_BASE` would break device boot in a way that only surfaces during firmware load.
- Study notes: the existence of a separate `rt3290.bin` is one of the few PCI-specific firmware distinctions in this subset.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800soc.c`
- Purpose: SoC/platform-device frontend for RT2800 WiSoC hardware using the same MMIO queue/interrupt machinery as PCI but different probe, EEPROM, power, and firmware expectations.
- Important symbols: `rt2800soc_disable_radio`, `rt2800soc_set_device_state`, `rt2800soc_read_eeprom`, stubbed firmware methods that `WARN_ON_ONCE`, `rt2x00soc_probe`, OF match table `ralink,rt2880-wifi`.
- Dependencies: platform bus, OF/device tree, optional clock, MMIO transport, generic RT2800 code, and rt2x00 core probe/remove/suspend/resume helpers.
- Integration role: instantiates `rt2x00_dev` directly from platform resources, sets `RT2X00_CHIP_INTF_SOC`, and then reuses the same shared ops layers as PCI for most runtime behavior.
- Risks: firmware callbacks deliberately warn and return dummy values, so this driver assumes firmware loading is not required on supported SoCs. EEPROM read hardcodes `ioremap(0x1F040000, EEPROM_SIZE)`, making it platform-specific and brittle outside the expected memory map.
- Study notes: compare its `rt2800_ops` table to PCI: register access is identical, but firmware and EEPROM sourcing differ sharply.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.c`
- Purpose: USB transport frontend implementing RT2800-specific queue control, descriptor layout, firmware loading, TX status retrieval, RX descriptor parsing, and USB device binding.
- Important symbols: `rt2800usb_tx_sta_fifo_read_completed`, `rt2800usb_async_read_tx_status`, `rt2800usb_autorun_detect`, `rt2800usb_write_firmware`, `rt2800usb_fill_rxdone`, `rt2800usb_queue_init`, and the large `usb_device_id` table.
- Dependencies: USB register/vendor request helpers from `rt2x00usb.h`, USB-specific descriptor definitions from `rt2800usb.h`, generic RT2800 shared code, mac80211, workqueue/hrtimer/kfifo core services.
- Integration role: provides the non-MMIO transport personality; unlike PCI/MMIO it has no IRQ/tasklet layer and instead polls TX status asynchronously via vendor reads and hrtimers.
- Risks: TX status processing is concurrency-heavy around `TX_STATUS_READING`; comments call out a race window explicitly. RX parsing depends on mixed inline descriptor layout (`RXINFO | RXWI | frame | RXD | USB pad`), so size or alignment mistakes can corrupt frame interpretation.
- Study notes: USB TX descriptors are split into `TXINFO` plus `TXWI`; beacon TXWI placement differs from normal TX. AutoRun detection changes firmware behavior and even clears `REQUIRE_FIRMWARE`.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800usb.h`
- Purpose: USB-specific firmware base and TX/RX descriptor format definitions.
- Important symbols: `FIRMWARE_RT2870`, `FIRMWARE_IMAGE_BASE`, `TXINFO_DESC_SIZE`, `RXINFO_DESC_SIZE`, `TXINFO_W0_*`, `RXINFO_W0_*`, `RXD_W0_*`.
- Dependencies: used directly by `rt2800usb.c` and indirectly by shared TX/RX processing assumptions in the core.
- Integration role: defines the binary contract between USB buffers and RT2800 USB silicon.
- Risks: USB RX descriptor fields are packed differently from MMIO, despite similar semantic names; reusing MMIO assumptions here would be wrong.
- Study notes: `TXINFO_W0_USB_DMA_TX_PKT_LEN` excludes the TXINFO header itself; that detail drives `rt2800usb_write_tx_desc`.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00.h`
- Purpose: main RT2X00 core header defining global driver state, callback interfaces, capability/state flags, per-link/antenna/interface structs, and utility helpers.
- Important symbols: `struct rt2x00_dev`, `struct rt2x00_ops`, `struct rt2x00lib_ops`, chip ID constants, state/capability flag enums, queue/tasklet/work members, EEPROM/RF helpers, and a large set of cross-module prototypes.
- Dependencies: Linux kernel core APIs, mac80211, debug/LED/dump/register/queue subsystems in adjacent headers.
- Integration role: the architectural backbone; every bus/frontend/shared module keys off `rt2x00_dev` and the ops tables declared here.
- Risks: many behaviors are controlled by capability bits (`REQUIRE_*`, `CAPABILITY_*`), so missing one during probe subtly changes queueing, crypto, power save, firmware, or tasklet semantics. `rt2x00_dev` mixes hard IRQ, tasklet, workqueue, timer, and mac80211 state, so lifetime ordering is critical.
- Study notes: read `struct rt2x00lib_ops` carefully; it partitions responsibilities between the generic core and bus/chip backends. The inline chip-interface helpers are heavily used for feature branching.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00config.c`
- Purpose: generic configuration translation layer from mac80211 concepts into RT2X00/RT2800 driver-facing configuration structures and device-state bookkeeping.
- Important symbols: `rt2x00lib_config_intf`, `rt2x00lib_config_erp`, `rt2x00lib_config_antenna`, `rt2x00lib_config`, and helper `rt2x00ht_center_channel`.
- Dependencies: mac80211 `ieee80211_conf`/`bss_conf`, RT2X00 timing constants and flags, queue stop/start helpers, link tuner reset logic, and per-driver config callbacks.
- Integration role: called by higher-level mac80211 glue to normalize interface type, TSF sync, ERP timing, channel/HT selection, power save/autowake, and antenna selection before invoking backend callbacks.
- Risks: antenna reconfiguration stops RX queue around the change and depends on correct radio-state checks. HT40 center-channel derivation is manual and warns on unknown channels; wrong tables in `spec.channels` would misconfigure RF.
- Study notes: this file is where core flags like `CONFIG_HT_DISABLED`, `CONFIG_CHANNEL_HT40`, `CONFIG_POWERSAVING`, and `CONFIG_MONITORING` are maintained.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00crypto.c`
- Purpose: generic hardware-crypto glue for TX descriptor population and RX/TX IV/ICV frame surgery.
- Important symbols: `rt2x00crypto_key_to_cipher`, `rt2x00crypto_create_tx_descriptor`, `rt2x00crypto_tx_overhead`, `rt2x00crypto_tx_copy_iv`, `rt2x00crypto_tx_remove_iv`, `rt2x00crypto_tx_insert_iv`, `rt2x00crypto_rx_insert_iv`.
- Dependencies: mac80211 key metadata, `skb_frame_desc`, TX/RX descriptor structs and crypto enums from the RT2X00 core.
- Integration role: shared helper layer used when devices advertise hardware crypto and when hardware strips or expects IV/EIV/MMIC/ICV differently than mac80211 buffer layout.
- Risks: frame reshaping uses `memmove`, `skb_push`, `skb_pull`, and alignment-sensitive offsets; bad header or IV lengths will corrupt buffers. AES ICV reinsertion only fills four bytes even though eight are logically present, relying on mac80211 not caring.
- Study notes: the core distinction is between copying IV for hardware use versus removing/reinserting IV from the actual skb presented back to mac80211.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.c`
- Purpose: debugfs support for live register access, queue stats, crypto stats, and frame dumping to userspace.
- Important symbols: `struct rt2x00debug_intf`, `rt2x00debug_dump_frame`, `rt2x00debug_update_crypto`, queue-dump read/poll/open/release handlers, generated register read/write file ops via `RT2X00DEBUGFS_OPS`, and register/debugfs tree creation in `rt2x00debug_register`.
- Dependencies: debugfs, skb queues, user-copy APIs, `rt2x00dump_hdr`, per-driver `struct rt2x00debug`, and optional crypto capability.
- Integration role: optional instrumentation layer attached during probe and removed on teardown/suspend; exposes both binary frame capture and low-level register poking.
- Risks: queue dump is single-reader only and can drop frames when the internal skb queue exceeds 20 entries. Register write paths accept user-provided values directly into backend debug hooks, so misuse can destabilize hardware.
- Study notes: the frame dump format is `[rt2x00dump_hdr][descriptor][frame]`; `SKBDESC_DESC_IN_SKB` controls whether the descriptor is copied separately.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00debug.h`
- Purpose: compact ABI for per-driver debug register access tables used by the generic debugfs implementation.
- Important symbols: `enum rt2x00debugfs_entry_flags`, `RT2X00DEBUGFS_REGISTER_ENTRY` macro, and `struct rt2x00debug` with CSR/EEPROM/BBP/RF/RFCSR accessors and metadata.
- Dependencies: references `struct rt2x00_dev`; consumed by `rt2x00debug.c` and populated by chip-specific drivers.
- Integration role: lets each driver declare which register spaces exist and how generic debugfs should index them.
- Risks: incorrect `word_base/word_size/word_count` or missing `RT2X00DEBUGFS_OFFSET` semantics would make debugfs address the wrong hardware locations.
- Study notes: this is metadata-only; the actual safety of register access depends entirely on the backend callbacks.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dev.c`
- Purpose: generic device lifecycle, HW registration, RX/TX completion processing, suspend/resume, work setup, queue/core component orchestration, and mac80211-visible hardware provisioning.
- Important symbols: `rt2x00lib_enable_radio/disable_radio`, `rt2x00lib_beacondone`, `rt2x00lib_pretbtt`, `rt2x00lib_txdone*`, `rt2x00lib_rxdone`, supported rate table, `rt2x00lib_probe_dev/remove_dev`, `rt2x00lib_suspend/resume`.
- Dependencies: almost every RT2X00 subsystem: queues, firmware, link tuner, LEDs, debugfs, rfkill, mac80211, timers, tasklets, BAR tracking, and per-driver ops.
- Integration role: this is the central core implementation behind all bus/chip frontends; frontends mostly provide ops tables and transport specifics while this file owns lifecycle and mac80211 interaction.
- Risks: RX/TX paths manipulate skb layout, DMA mappings, status propagation, BAR matching, power-save reactions, and queue indices; bugs here affect all transports. Probe/remove and suspend/resume ordering is complex and relies on state bits to avoid use-after-free or double stop/start.
- Study notes: `rt2x00lib_probe_dev` is the top-down initialization map. `rt2x00lib_rxdone` and `rt2x00lib_txdone` are the key shared data-path completions.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00dump.h`
- Purpose: userspace-visible binary frame-dump header and dump-type enum for debugfs packet capture.
- Important symbols: `enum rt2x00_dump_type`, `struct rt2x00dump_hdr`, `DUMP_HEADER_VERSION`.
- Dependencies: consumed by `rt2x00debug.c`; intended for external tooling as a stable exported format.
- Integration role: defines the ABI between kernel debugfs dump output and userland analyzers.
- Risks: comments explicitly require new fields to be appended only; changing layout or semantics would break older readers.
- Study notes: the dump stream always prefixes raw descriptor and 802.11 frame bytes with this header, not a textual format.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00firmware.c`
- Purpose: generic firmware request, validation dispatch, load dispatch, and release management.
- Important symbols: `rt2x00lib_request_firmware`, `rt2x00lib_load_firmware`, `rt2x00lib_free_firmware`.
- Dependencies: Linux firmware loader, per-driver firmware name/check/load hooks in `rt2x00lib_ops`, LED helper for post-load reset.
- Integration role: shared loader used during start/probe for devices marked `REQUIRE_FIRMWARE`; bus-specific code only supplies filenames and transport-specific write logic.
- Risks: firmware version is inferred from trailing bytes `fw->data[fw->size - 4/-3]`; malformed but loadable blobs could misreport version. Validation errors all collapse to load failure after logging.
- Study notes: check/load are split: `check_firmware` returns `FW_*` status, while `load_firmware` actually programs the device.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00leds.c`
- Purpose: generic LED registration and runtime control for radio, association, activity, and signal-quality indications.
- Important symbols: `rt2x00leds_led_quality`, `rt2x00led_led_activity`, `rt2x00leds_led_assoc`, `rt2x00leds_led_radio`, register/unregister/suspend/resume helpers.
- Dependencies: LED classdev API, `struct rt2x00_led`, and core driver state including RSSI offset and wiphy naming.
- Integration role: optional peripheral layer registered by the generic device core; backend drivers populate LED callbacks/types elsewhere.
- Risks: quality LED brightness calculation depends on positive RSSI after applying `rssi_offset`; incorrect offset skews indication. Suspend/unregister paths must avoid touching inaccessible hardware, reflected in the guarded logic.
- Study notes: LED names are derived from `driver-phy::role`, and throughput-trigger blink defaults are set elsewhere in device probe.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00leds.h`
- Purpose: minimal LED type and state definitions shared by the LED helper code and device state.
- Important symbols: `enum led_type`, `struct rt2x00_led`, `LED_INITIALIZED`, `LED_REGISTERED`.
- Dependencies: embeds `struct led_classdev` and references `struct rt2x00_dev`.
- Integration role: provides the per-LED object stored inside `rt2x00_dev`.
- Risks: flags are simple bitfields with no locking here; lifetime discipline comes from higher layers.
- Study notes: the same `rt2x00_led` struct is reused for radio, assoc, and quality/activity roles.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00lib.h`
- Purpose: shared library header for queue helpers, link tuning, config entry points, firmware/debug/crypto/LED optional hooks, and rate metadata.
- Important symbols: timing constants (`WATCHDOG_INTERVAL`, `LINK_TUNE_INTERVAL`), `struct rt2x00_rate`, `rt2x00_supported_rates`, `RATE_MCS`, many queue/link/firmware/debug/crypto prototypes, and config-dependent inline stubs.
- Dependencies: layered on top of `rt2x00.h`; conditionally compiled features depend on `CONFIG_RT2X00_LIB_*`.
- Integration role: public API for the RT2X00 shared library used by bus/chip drivers and adjacent core modules.
- Risks: compile-time feature guards change behavior materially by replacing subsystems with no-op stubs; callers must tolerate those variants.
- Study notes: if tracing a feature, this header tells whether it is mandatory or gated behind Kconfig.

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00link.c`
- Purpose: generic link-quality tracking, antenna diversity, periodic tuner work, periodic watchdog work, and RSSI-based LED updates.
- Important symbols: `DEFAULT_RSSI`, antenna diversity helpers, `rt2x00link_update_stats`, `rt2x00link_start/stop/reset_tuner`, `rt2x00link_tuner`, `rt2x00link_start/stop_watchdog`, `rt2x00link_register`.
- Dependencies: EWMA RSSI support, delayed work, core link/antenna structs from `rt2x00.h`, driver callbacks for `link_stats`, `link_tuner`, `gain_calibration`, `vco_calibration`, and `watchdog`.
- Integration role: shared periodic control loop run by the generic core once the radio is up; backend drivers provide chip-specific calibration/tuning implementations.
- Risks: antenna diversity changes live antenna configuration and resets quality statistics; bad thresholds or backend antenna programming can destabilize reception. Tuner runs under `conf_mutex` to avoid races with reconfiguration, indicating concurrent access risk.
- Study notes: software diversity alternates between evaluation and sampling phases every other tuning interval; only STA mode feeds most of the signal-quality logic.
