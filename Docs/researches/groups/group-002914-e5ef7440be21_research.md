## `sources/bpf-next/drivers/net/wireless/ti/wl1251/init.c`
- Purpose: staged wl1251 firmware/hardware bring-up after boot, covering template reservation, memory map fetch, data-path discovery, RX/TX queue configuration, PHY defaults, coexistence, beacon handling, and power authorization.
- Important symbols/config: `wl1251_hw_init()` is the orchestrator; helpers such as `wl1251_hw_init_mem_config()`, `wl1251_hw_init_tx_queue_config()`, and `wl1251_hw_init_rx_config()` wrap ACX/CMD transactions. TX queue thresholds are derived from `wl->target_mem_map->num_tx_mem_blocks`, and empty firmware templates are reserved with `wl1251_cmd_template_set()` / `wl1251_cmd_vbm()`.
- Dependencies/integration: depends on ACX configurators (`wl1251_acx_*`), command layer (`wl1251_cmd_*`), template structs from `wl12xx_80211.h`, and the shared `wl1251` state (`target_mem_map`, `data_path`, `channel`, `default_key`). This is called from `wl1251_op_start()` in `main.c` after firmware boot.
- Risks/study notes: many ACX calls ignore partial rollback; only `data_path` and `target_mem_map` are freed on late failure. `wl1251_hw_init_tx_queue_config()` does not check return values of `wl1251_acx_ac_cfg()`, so EDCA config failures may be silently missed. `wl1251_hw_init_txq_fill()` hard-codes QoS mapping and percent-based thresholds, so queue sizing is firmware-memory sensitive.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/init.h`
- Purpose: local init-time constants and prototypes for wl1251 bring-up.
- Important symbols/config: defines access categories `AC_BE`..`AC_VO`, EDCA contention values (`CWMIN_*`, `CWMAX_*`), AIFS constants, and `TXOP_*` defaults used during ACX queue setup.
- Dependencies/integration: includes `wl1251.h`; consumed mainly by `init.c` and by any code needing the init entrypoints.
- Risks/study notes: values are policy constants rather than negotiated runtime parameters; comments indicate legacy assumptions and one typo (`defult`) but no behavior impact.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/io.c`
- Purpose: translates logical wl1251 memory/register accesses into bus-visible addresses and programs the hardware partition window.
- Important symbols/config: `wl1251_io_reg_table[]` maps abstract `ACX_REG_*` indices to concrete offsets; `wl1251_translate_reg_addr()` handles chip-specific register indirection; `wl1251_set_partition()` defines virtual mem/register windows and writes a `wl1251_partition_set` to `HW_ACCESS_PART0_SIZE_ADDR`.
- Dependencies/integration: uses bus hooks in `wl->if_ops`, constants from `reg.h`/`io.h`, and shared address fields in `struct wl1251`. All higher-level command/RX/TX code routes through these helpers.
- Risks/study notes: address translation assumes caller passes either a table index or a full hardware address; misuse can silently remap. Partition overlap is truncated rather than rejected, so bad callers may proceed with clipped windows.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/io.h`
- Purpose: exposes low-level 32-bit and ELP register access helpers plus partition/memory IO APIs.
- Important symbols/config: `HW_ACCESS_*` constants describe the host-visible partition registers and max ranges; inline `wl1251_read32()` / `wl1251_write32()` perform endian conversion through the transport; `wl1251_read_elp()` / `wl1251_write_elp()` use bus-specific fast paths if available.
- Dependencies/integration: depends on `wl1251.h`; used by boot, power-save, RX/TX, EEPROM, and register access code.
- Risks/study notes: `wl->buffer_32` is reused scratch storage inside `struct wl1251`, so callers rely on the driver’s external serialization rather than per-access isolation.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/main.c`
- Purpose: core wl1251 mac80211 driver logic: power/firmware loading, start-stop lifecycle, interrupt work, join/scan/key/filter handling, MAC/NVS/EEPROM setup, and `ieee80211_ops` registration.
- Important symbols/config: `wl1251_op_start()` powers, boots, initializes, and publishes firmware version; `wl1251_irq_work()` is the central interrupt bottom half; `wl1251_op_config()`, `wl1251_op_bss_info_changed()`, `wl1251_op_set_key()`, and `wl1251_op_hw_scan()` bridge mac80211 state to firmware commands. Static rate/channel tables define 2.4 GHz capabilities only.
- Dependencies/integration: depends broadly on `boot`, `acx`, `cmd`, `event`, `rx`, `tx`, `ps`, `debugfs`, and Linux firmware/mac80211 APIs. `wl1251_alloc_hw()` seeds all persistent state and transport-neutral work items; transport drivers call `wl1251_init_ieee80211()`.
- Risks/study notes: many operations require `wl1251_ps_elp_wakeup()` discipline, so missed sleep/wake pairing can leave the chip unavailable. IRQ handling includes a firmware-bug workaround based on RX counters, suggesting fragile host/FW synchronization. MAC sourcing falls back to a randomized Nokia OUI and writes it back to NVS, which mutates calibration data in memory.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.c`
- Purpose: manages wl1251 power-save modes and ELP entry/exit.
- Important symbols/config: `wl1251_ps_elp_sleep()` schedules delayed ELP entry, `wl1251_ps_elp_wakeup()` polls `HW_ACCESS_ELP_CTRL_REG_ADDR` until `ELPCTRL_WLAN_READY`, and `wl1251_ps_set_mode()` sequences firmware ACX/CMD state for active, power-save, and idle modes.
- Dependencies/integration: depends on ELP register definitions from `reg.h`, low-level IO helpers, and ACX/CMD power-save primitives. Called from config, IRQ, TX, scan, and stop/start paths.
- Risks/study notes: wakeup uses polling instead of interrupt completion, noted as a temporary simplification. Mode transitions are multi-step and not transactional; partial failures may leave firmware state different from `wl->station_mode`.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/ps.h`
- Purpose: declares wl1251 power-save/ELP APIs.
- Important symbols/config: `wl1251_ps_set_mode()`, `wl1251_ps_elp_sleep()`, `wl1251_ps_elp_wakeup()`, `wl1251_elp_work()`.
- Dependencies/integration: includes `wl1251.h` and `acx.h`; imported anywhere the driver needs chip wake/sleep transitions.
- Risks/study notes: header itself is simple; the important study point is that nearly all runtime command paths depend on these functions for safe bus access.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/reg.h`
- Purpose: wl1251 hardware register map, interrupt bit definitions, RX filter presets, chip IDs, firmware-load constants, and rate/modulation encodings.
- Important symbols/config: defines `REGISTERS_BASE`, ELP/EEPROM/control registers, `enum wl12xx_acx_int_reg`, RX config/filter macros, interrupt trigger bits, firmware chunk/header sizes, and rate enums shared by RX/TX parsing.
- Dependencies/integration: consumed across the entire wl1251 stack, especially IO translation, boot, IRQ, RX, TX, and power-save code.
- Risks/study notes: this header mixes several domains: physical addresses, ACX logical indices, RX policy bits, rate tables, and boot constants. Duplicate `EE_*` macros appear later in the file for compatibility naming; understanding which identifiers are raw addresses vs logical enum slots matters.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.c`
- Purpose: wl1251 receive path over firmware double-buffered RX rings.
- Important symbols/config: `wl1251_rx_header()` reads the current descriptor, `wl1251_rx_status()` converts firmware metadata to `ieee80211_rx_status`, `wl1251_rx_body()` copies packet payload out of device memory, and `wl1251_rx_ack()` notifies firmware via `INTR_TRIG_RX_PROC{0,1}`.
- Dependencies/integration: depends on `wl->data_path` addresses learned during init, rate/modulation constants from `reg.h`/`rx.h`, ACX TSF query for IBSS beacons, and mac80211 `ieee80211_rx_ni()`.
- Risks/study notes: rate mapping is manual and special-cases the ambiguous `0x0a` encoding for 1 vs 12 Mbps. Packet copy uses the descriptor-provided length and a hard-coded extra `+ 20` offset after the descriptor, which is firmware-layout knowledge worth verifying when auditing ABI changes.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/rx.h`
- Purpose: wl1251 RX-path constants and RX descriptor ABI.
- Important symbols/config: `struct wl1251_rx_descriptor` defines the packed firmware RX metadata layout; macros describe alignment, PLCP header length, packet ID extraction, and descriptor flags such as FCS/decrypt/MIC indicators.
- Dependencies/integration: included by `wl1251.h` and `rx.c`; the structure layout is bus/firmware ABI critical.
- Risks/study notes: comments document target-side semantics but not host validation; malformed firmware data can directly influence allocation length, signal/noise reporting, and rate selection.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/sdio.c`
- Purpose: SDIO transport binding for wl1251, including raw data IO, ELP byte accesses, IRQ plumbing, runtime PM power control, and probe/remove.
- Important symbols/config: `wl1251_sdio_ops` supplies the transport vtable; `wl1251_sdio_read_elp()` uses `sdio_writeb_readb()` because plain CMD52 reads are unsuitable for RAW access; probe chooses either dedicated out-of-band IRQ or SDIO IRQ and honors DT property `ti,wl1251-has-eeprom`.
- Dependencies/integration: depends on `wl1251_alloc_hw()`, `wl1251_init_ieee80211()`, and the generic transport contract in `struct wl1251_if_operations`.
- Risks/study notes: `wl1251_sdio_ops` is a writable static object and probe mutates its `enable_irq`/`disable_irq` function pointers globally, so multiple devices with different IRQ modes would share last-writer-wins behavior. Remove unconditionally calls `sdio_release_irq()` even when a dedicated GPIO/line IRQ was used.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.c`
- Purpose: SPI transport binding for wl1251, including WSPI reset/wakeup framing, SPI data IO, GPIO-controlled power, IRQ request, and probe/remove.
- Important symbols/config: `wl1251_spi_reset()` sends an all-`0xff` WSPI reset pattern; `wl1251_spi_wake()` builds the 8-byte WSPI init command with CRC7 and byte-swaps it; `wl1251_spi_read()` / `wl1251_spi_write()` construct 32-bit WSPI bus commands around raw transfers.
- Dependencies/integration: depends on SPI core, optional `ti,power` GPIO, regulator `vio`, and the common wl1251 alloc/init paths.
- Risks/study notes: SPI transfers ignore return codes from `spi_sync()`, so transport errors are not propagated upward. Probe failure path calls `ieee80211_free_hw(hw)` instead of `wl1251_free_hw(wl)`, which is safe before full init but bypasses cleanup symmetry.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.h`
- Purpose: defines WSPI command and initialization bitfields for the wl1251 SPI transport.
- Important symbols/config: `WSPI_CMD_*` fields encode read/write commands; `WSPI_INIT_CMD_*` fields define the wake/init sequence; `HW_ACCESS_WSPI_FIXED_BUSY_LEN` derives from `WL1251_BUSY_WORD_LEN`.
- Dependencies/integration: consumed only by `spi.c`; also includes `cmd.h`, `acx.h`, and `reg.h` for shared constants.
- Risks/study notes: bus framing here is ABI-sensitive; the byte order and CRC behavior in `spi.c` depend directly on these macros.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.c`
- Purpose: wl1251 transmit path, including queue occupancy checks, firmware TX header construction, double-buffer writes, completion processing, and mac80211 status return.
- Important symbols/config: `wl1251_tx_frame()` is the per-packet engine; `wl1251_tx_fill_hdr()` fills `struct tx_double_buffer_desc`; `wl1251_tx_send_packet()` handles TKIP IV insertion and 4-byte alignment; `wl1251_tx_complete()` drains the firmware completion ring and wakes stopped queues when space returns.
- Dependencies/integration: depends on `wl->data_path`, TX descriptor/result ABI from `tx.h`, interrupt bits from `reg.h`, ELP wake/sleep from `ps.c`, and mac80211 TX status APIs.
- Risks/study notes: queue occupancy is inferred from modulo counters and assumes the firmware’s `data_out_count` semantics. `wl1251_tx_parse_status()` uses a static buffer, safe only because it is used for debug formatting under driver serialization. The alignment/TKIP rewrite logic mutates SKBs in place and is a key place to inspect for header-space regressions.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/tx.h`
- Purpose: wl1251 TX-path constants and firmware-visible TX descriptor/result layouts.
- Important symbols/config: `struct tx_control`, `struct tx_double_buffer_desc`, and `struct tx_result` are packed transport/firmware ABIs; `wl1251_tx_get_queue()` maps mac80211 queue IDs to firmware QoS ACs.
- Dependencies/integration: included by `tx.c` and indirectly by allocation/headroom code in `main.c`.
- Risks/study notes: descriptor fields are tightly packed bitfields and endian-sensitive; any compiler/layout assumptions are kernel-ABI critical. Comments document a 16-entry cyclic completion ring, matching `wl->tx_frames[16]`.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/wl1251.h`
- Purpose: central wl1251 driver state, logging macros, defaults, transport interface, partition structures, and public entrypoints.
- Important symbols/config: `struct wl1251` holds transport callbacks, work items, firmware assets, RX/TX bookkeeping, MAC/association state, and shared scratch buffers. Logging macros are compile-time gated by `DEBUG_LEVEL`; defaults include RX filters, beacon/DTIM/channel, firmware file names, partition presets, and queue watermarks.
- Dependencies/integration: included everywhere in wl1251; `struct wl1251_if_operations` is the abstraction layer implemented by SPI/SDIO.
- Risks/study notes: state is broad and mutable, so locking discipline (`mutex`, `wl_lock`) is central. `buffer_32`, `buffer_cmd`, and `buffer_busyword` show the driver reuses embedded scratch storage instead of stack allocations for some bus operations.

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/wl12xx_80211.h`
- Purpose: local 802.11 template/IE structure definitions used for firmware template programming.
- Important symbols/config: declares CCK/OFDM rate masks, generic packed IE/header structs, and template layouts for beacon, probe request/response, null data, QoS null, and PS-Poll frames.
- Dependencies/integration: used by `init.c` for empty template reservation sizes and by `main.c` for building firmware templates.
- Risks/study notes: these are not generic mac80211 headers; they encode firmware-expected wire-layout templates, so padding/packing is ABI-relevant.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/Kconfig`
- Purpose: build-time configuration entry for the newer wl12xx driver family.
- Important symbols/config: `config WL12XX` depends on `MAC80211`, selects `WLCORE`, and explicitly excludes wl1251 support.
- Dependencies/integration: drives whether `drivers/net/wireless/ti/wl12xx/Makefile` objects are built.
- Risks/study notes: the help text matters architecturally: wl1251 remains a separate driver, while wl12xx is layered atop wlcore.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/Makefile`
- Purpose: object list for the wl12xx module.
- Important symbols/config: `wl12xx-objs = main.o cmd.o acx.o debugfs.o scan.o event.o`; `obj-$(CONFIG_WL12XX) += wl12xx.o`.
- Dependencies/integration: ties the wl12xx frontend into the kernel build; notably delegates most shared logic to `wlcore`.
- Risks/study notes: `scan.o` is listed but not present in the prompt, so scan integration should not be inferred beyond references.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.c`
- Purpose: wl12xx-specific ACX command wrapper currently for host interface bitmap configuration.
- Important symbols/config: `wl1271_acx_host_if_cfg_bitmap()` allocates `struct wl1271_acx_host_config_bitmap`, fills `host_cfg_bitmap`, and sends `ACX_HOST_IF_CFG_BITMAP`.
- Dependencies/integration: uses `wl1271_cmd_configure()` from wlcore; called during wl12xx hardware init to enable host-side features such as RX FIFO and SDIO TX padding.
- Risks/study notes: tiny file but functionally important because host/FW interface mode must be set before memory configuration.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/acx.h`
- Purpose: wl12xx-specific ACX structures and event/statistics definitions layered on wlcore.
- Important symbols/config: `WL12XX_ACX_ALL_EVENTS_VECTOR` / `WL12XX_INTR_MASK` define interrupt policy; `struct wl12xx_acx_statistics` and nested structs describe firmware statistics exposed via debugfs.
- Dependencies/integration: included by wl12xx main/debugfs code and by consumers that read firmware stats.
- Risks/study notes: these structures are packed firmware ABI mirrors; debugfs field mapping in `debugfs.c` assumes exact layout stability.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.c`
- Purpose: wl12xx-specific firmware command builders for NVS/INI radio and general parameters plus channel switch.
- Important symbols/config: `wl1271_cmd_general_parms()`, `wl128x_cmd_general_parms()`, `wl1271_cmd_radio_parms()`, `wl128x_cmd_radio_parms()`, and `wl1271_cmd_ext_radio_parms()` marshal calibration/config data from `wl->nvs` and platform clocks into test commands. `wl12xx_cmd_channel_switch()` packages mac80211 CSA state for firmware.
- Dependencies/integration: depends on wlcore command APIs, NVS structure definitions from unseen headers, and private config in `struct wl12xx_priv`.
- Risks/study notes: heavy reliance on `wl->nvs` contents means format compatibility is critical. The code mutates in-memory NVS FEM manufacturer based on firmware reply, so later logic depends on command round-trips, not just original file contents.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.h`
- Purpose: command IDs and packed command payload definitions for wl12xx-specific test/config commands.
- Important symbols/config: defines `TEST_CMD_INI_FILE_*` IDs and command structs for general params, radio params, extended RF params, and channel switch.
- Dependencies/integration: included by `cmd.c` and `main.c`; fields embed wlcore headers plus wl12xx config structures.
- Risks/study notes: these are firmware ABI payloads, so size/packing/alignment are critical. Some structs include explicit padding fields to stabilize layout.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/conf.h`
- Purpose: wl12xx private configuration schema fragments, mainly RF compensation tables and Soft Gemini parameter indices.
- Important symbols/config: `CONF_TX_PWR_COMPENSATION_LEN_{2,5}` size per-band compensation arrays; `struct wl12xx_conf_rf` and `struct wl12xx_priv_conf` store per-platform private config; `enum wl12xx_sg_params` indexes a large coexistence parameter table.
- Dependencies/integration: consumed by wl12xx `main.c` static defaults and by `cmd.c` when programming RF parameters.
- Risks/study notes: enum values are array indices into config blobs, so order is effectively ABI for driver-internal configuration serialization.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/debugfs.c`
- Purpose: publishes wl12xx firmware statistics into debugfs using wlcore helper macros.
- Important symbols/config: repeated `WL12XX_DEBUGFS_FWSTATS_FILE()` instantiations create per-field readers; `wl12xx_debugfs_add_files()` builds the module subdirectory and `fw_stats` tree and registers each stat node.
- Dependencies/integration: depends on `wl12xx_acx_statistics` layout from `acx.h` and generic debugfs helpers from `../wlcore/debugfs.h`.
- Risks/study notes: debugfs exposure is layout-coupled; stale field names or reordered stats would silently misreport firmware counters.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/debugfs.h`
- Purpose: declaration for wl12xx debugfs file registration.
- Important symbols/config: `wl12xx_debugfs_add_files(struct wl1271 *wl, struct dentry *rootdir)`.
- Dependencies/integration: used by `wl12xx_ops.debugfs_init` in `main.c`.
- Risks/study notes: no standalone risk; its importance is as the handoff point between wlcore’s generic debugfs setup and wl12xx-specific stats.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.c`
- Purpose: wl12xx mailbox event decoding and event-wait adaptation on top of wlcore.
- Important symbols/config: `wl12xx_wait_for_event()` maps generic wlcore wait events to wl12xx mailbox bits; `wl12xx_process_mailbox_events()` masks `events_vector` against firmware `events_mask` and dispatches scan, RSSI, BA, channel switch, retry, inactive-station, and ROC notifications.
- Dependencies/integration: depends on `struct wl12xx_event_mailbox`, wlcore event helpers, and scan helpers.
- Risks/study notes: dispatch is bit-driven and tolerant of unknown bits by omission; if firmware adds events without driver updates they are silently ignored.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/event.h`
- Purpose: wl12xx mailbox event bit definitions and mailbox structure layout.
- Important symbols/config: event bit constants `*_EVENT_ID` map to mailbox `events_vector`; `struct wl12xx_event_mailbox` is the packed firmware-to-host notification block.
- Dependencies/integration: used by `event.c` and wlcore allocation in `main.c` (`sizeof(struct wl12xx_event_mailbox)`).
- Risks/study notes: packed mailbox layout is firmware ABI. Several fields are role/bitmap encoded and need matching interpretation in dispatch code.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/main.c`
- Purpose: wl12xx frontend driver built on wlcore: static configuration defaults, chip identification, clock/PLL/boot setup, interrupt enablement, transport-neutral ops table, firmware-status conversion, MAC/fuse handling, and platform probe/remove.
- Important symbols/config: very large `wl12xx_conf` and `wl12xx_default_priv_conf` seed coexistence, RX/TX, PM, scan, HT, memory, FM-coex, fwlog, rate, and recovery policy. `wl12xx_ops` wires wlcore callbacks for boot, event processing, TX/RX formatting, keying, scan, debugfs, and channel switch. `wl12xx_setup()` resolves refclock/TCXO either from platform data or module params `fref`/`tcxo`.
- Dependencies/integration: heavily depends on wlcore subsystems (`boot`, `io`, `acx`, `tx`, `rx`, debug, scan) and on wl12xx-specific `cmd`, `acx`, `event`, `debugfs`, `conf`, and register definitions. Platform probe allocates via `wlcore_alloc_hw()` and registers through `wlcore_probe()`.
- Risks/study notes: clock/PLL selection paths are chip- and board-sensitive, with several direct top-register accesses and fallback heuristics. `wl12xx_pre_boot()` / `wl12xx_pre_upload()` perform strict sequencing across partitions, DRPW, ELP, and soft reset; this is the main place to study boot ABI. The file also documents the architectural split: wl12xx is mostly a configuration/ops layer over wlcore, unlike wl1251’s self-contained driver.

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/reg.h`
- Purpose: wl12xx register map and boot/PLL/top-register constants for the wlcore-backed generation.
- Important symbols/config: defines partition-visible register addresses, interrupt registers, OCP/top-register access protocol, ELP/DRPW/PLL control registers, clock-detection bits, chip fuse/PG version accessors, and boot constants such as `WL12XX_EEPROMLESS_IND`.
- Dependencies/integration: consumed primarily by `wl12xx/main.c` boot/setup logic and indirectly by wlcore register access via the `rtable`.
- Risks/study notes: like wl1251 `reg.h`, this mixes physical addresses and semantic bitfields; the OCP/top-register access protocol (`OCP_CMD_*`, ready/status bits) is especially important because boot code depends on polling these correctly.
