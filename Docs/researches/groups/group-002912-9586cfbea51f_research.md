## `sources/bpf-next/drivers/net/wireless/silabs/wfx/traces.h`
- Defines Linux tracepoints for the `wfx` driver: HIF message send/receive, MMIO-style register I/O, piggyback control words, BH stats, TX stats, and queue occupancy.
- The large enum/macro blocks (`_hif_msg_list`, `_hif_mib_list`, `wfx_reg_list_enum`) exist to satisfy `TRACE_DEFINE_ENUM()` plus `__print_symbolic()` formatting; this is trace infrastructure glue rather than runtime logic.
- `DECLARE_EVENT_CLASS(hif_data)` captures parsed HIF headers, optional MIB IDs for `READ_MIB`/`WRITE_MIB`, and up to 128 payload bytes. `io_data`/`io_data32` do the same for register/buffer access.
- Depends on `bus.h`, `hif_api_cmd.h`, `hif_api_mib.h`, and mac80211 types for queue and rate interpretation. The `queues_stats` event also depends on `struct wfx_dev`, `struct wfx_vif`, `struct wfx_queue`, and `wvif_iterate()`.
- Integration role: this header is the observability surface for the WFX driver. The `_trace_*` macros give call sites a shorter API while keeping tracepoint generation centralized here.
- Risks/study notes: `tx_stats` hard-codes a `hw_rate[]` mapping with a “keep sync with wfx_rates in main.c” comment, so rate decode can silently drift. Buffer-length math in trace assignments assumes valid HIF lengths and correct header sizing.

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/wfx.h`
- Declares the main WFX driver state: `struct wfx_dev` for device-wide bus/firmware/queue state and `struct wfx_vif` for per-interface scan/ROC/queue context.
- Important fields are the bus hooks (`hwbus_ops`, `hwbus_priv`), HIF command/indication state, TX pending queues and locks, RX/TX stats locks, and the per-VIF work/completion objects for scan and power-management coordination.
- Includes most of the driver’s internal subsystem headers (`bh.h`, `data_tx.h`, `main.h`, `queue.h`, `hif_tx.h`) and mac80211/kernel synchronization primitives, so it functions as the central private header.
- Inline helpers implement driver-specific conversions and iteration: `wvif_to_vif()`, `wdev_to_wvif()`, `wvif_iterate()`, `wvif_count()`, plus utility helpers `memreverse()` and `memzcmp()`.
- Integration role: this is the type boundary shared by the WFX bus, BH, queue, and mac80211-facing code.
- Risks/study notes: `wdev_to_wvif()` explicitly hardens the array lookup with `array_index_nospec()`, which is worth noting as a Spectre mitigation. `memzcmp()` is a specialized “all bytes equal to zero?” helper, not a general comparator.

## `sources/bpf-next/drivers/net/wireless/st/Kconfig`
- Introduces the `WLAN_VENDOR_ST` menu gate for STMicroelectronics wireless drivers.
- The only visible integration is `source "drivers/net/wireless/st/cw1200/Kconfig"`, so this subtree currently exposes CW1200 configuration only.
- Dependency role is purely Kconfig/menu structure; no build objects are selected here directly.
- Study note: disabling `WLAN_VENDOR_ST` only hides vendor questions, matching common kernel wireless menu structure.

## `sources/bpf-next/drivers/net/wireless/st/Makefile`
- Build entry for the ST wireless subtree.
- Only exports `cw1200/` when `CONFIG_CW1200=y/m`.
- Integration role: this is the handoff from the vendor directory into the actual driver subtree.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/Kconfig`
- Defines the core `CW1200` tristate driver and its two transport variants, `CW1200_WLAN_SDIO` and `CW1200_WLAN_SPI`.
- Core depends on `MAC80211 && CFG80211`; bus variants add `MMC` or `SPI`.
- Help text documents an important architectural fact: the core is transport-agnostic, and platform-specific reset/clock/power data is expected from board code.
- Integration role: chooses whether only the common core or also SDIO/SPI frontends are built.
- Study note: the SDIO help explicitly calls out `cw1200_sdio_set_platform_data()` as the override path for non-default boards.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/Makefile`
- Splits the driver into a common object archive (`cw1200_core-y`) and separate transport objects (`cw1200_wlan_sdio-y`, `cw1200_wlan_spi-y`).
- `CONFIG_PM` adds `pm.o` into the common core.
- Integration role: shows the internal subsystem breakdown: firmware I/O, tx/rx, main, queue, hwio, BH, WSM, STA, scan, debug, plus optional PM.
- Study note: object grouping makes the core reusable across SDIO and SPI frontends.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/bh.c`
- Implements the CW1200 “bottom half” worker: IRQ wakeup, message queue servicing, RX/TX pumping, power-save wake/sleep transitions, and suspend/resume coordination.
- Key entry points are `cw1200_register_bh()`, `cw1200_unregister_bh()`, `cw1200_irq_handler()`, `cw1200_bh_wakeup()`, `cw1200_bh_suspend()`, and `cw1200_bh_resume()`. Internally, `cw1200_bh()` is the long-running worker loop.
- RX/TX helpers are transport-neutral: `cw1200_bh_rx_helper()` reads queue-mode frames via `cw1200_data_read()`, parses `struct wsm_hdr`, handles special indications and TX-buffer release, then hands frames to `wsm_handle_rx()`. `cw1200_bh_tx_helper()` gets packets from `wsm_get_tx()`, fills sequence numbers, aligns length with `hwbus_ops->align_size()`, and writes via `cw1200_data_write()`.
- Depends on `hwio.h`, `wsm.h`, `hwbus.h`, `debug.h`, `fwio.h`, and the shared state in `struct cw1200_common`; it is the bridge between bus-level interrupts and higher WSM/mac80211 processing.
- Integration role: this is the driver’s central runtime scheduler for firmware I/O and queue-mode flow control.
- Risks/study notes: `rx_resync` in `cw1200_bh_rx_helper()` is local, so sequence resync state does not persist across calls. In the TX path, `pending_tx = tx` happens after `tx` was cleared, so the “retry later” path is easy to misread and worth checking against intended behavior.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/bh.h`
- Public BH interface for the rest of the CW1200 driver.
- Exposes lifecycle (`register/unregister`), wakeup/IRQ entry points, suspend/resume hooks, TX-buffer release, and BH-thread-only power-save enablement.
- Dependency role: imported by core, PM, firmware, and STA code that need to coordinate with the worker.
- Study note: the comment on `cw1200_enable_powersave()` is important; it documents thread-context expectations.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200.h`
- Declares the main CW1200 private state and core driver constants. `struct cw1200_common` aggregates transport hooks, queue state, firmware/WSM state, scan/join/AP state, PM state, and debug state.
- Important enums encode driver-visible protocol state: `cw1200_join_status` and `cw1200_link_status`. `struct cw1200_link_entry` tracks AP-mode per-station power-save buffering state.
- Includes most internal subsystems (`queue.h`, `wsm.h`, `scan.h`, `txrx.h`, `pm.h`), so this is the central private header for the whole transport/core split.
- Integration role: every major subsystem shares this struct; bus frontends populate transport fields, BH uses queue/firmware fields, STA/scan code uses join and AP fields.
- Risks/study notes: this struct is large and heavily shared, so lock domains matter. Small helpers like `cw1200_is_ht()`, `cw1200_ht_greenfield()`, and `cw1200_ht_ampdu_density()` encode firmware-facing HT interpretation and are reused by association logic.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_sdio.c`
- SDIO transport frontend: wires the generic core to `sdio_func`, board platform data, GPIO power/reset, and IRQ subscription.
- `struct hwbus_priv` stores the SDIO function, core pointer, and resolved platform data. `cw1200_sdio_hwbus_ops` supplies bus operations used by the common core (`memcpy_fromio`, `memcpy_toio`, `lock`, `unlock`, `align_size`, `power_mgmt`).
- Probe flow is `cw1200_sdio_probe()` -> enable SDIO function -> subscribe IRQ -> `cw1200_core_probe()`. Module init/exit also powers hardware on/off around driver registration.
- Depends on MMC/SDIO APIs, GPIO consumer APIs, platform data from `<linux/platform_data/net-cw1200.h>`, and the generic CW1200 core/hwio layers.
- Integration role: this file is the SDIO-specific transport adapter; all firmware logic stays in the shared core.
- Risks/study notes: the code explicitly says it only supports one device per system, using global platform data and global GPIO state. `status = cw1200_sdio_irq_subscribe(self);` is immediately overwritten by `cw1200_core_probe()`, so IRQ subscription failures are not propagated cleanly.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_spi.c`
- SPI transport frontend mirroring the SDIO driver, with a custom `hwbus_priv` that includes a spinlock-backed claim/release protocol, waitqueue, and transport GPIOs.
- The SPI bus ops perform address translation (`SDIO_TO_SPI_ADDR`), endian/word-size adjustments, and raw `spi_sync()` transfers. `cw1200_spi_hwbus_ops` then feeds these operations into the shared core.
- Probe flow sets SPI timing/mode/BPW, acquires optional `reset`/`powerup` GPIOs, powers up the device, subscribes IRQ, and invokes `cw1200_core_probe()`.
- Depends on SPI core, GPIO consumers, platform data, and the common CW1200 core/hwio interface.
- Integration role: this is the alternative transport adapter for the same core protocol and firmware logic.
- Risks/study notes: `cw1200_spi_memcpy_toio()` byteswaps the caller buffer in place even though the parameter is `const void *`, so the transport mutates shared TX memory temporarily. Also, the result of `cw1200_spi_irq_subscribe()` is overwritten by `cw1200_core_probe()` just like the SDIO path, and `gpiod_set_consumer_name(self->reset, "cw1200_wlan_powerup")` appears to target the wrong descriptor.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/debug.c`
- Implements debugfs support for runtime inspection: status dump, firmware counters dump, and a write-only knob to enable raw WSM hex dumps.
- `cw1200_status_show()` prints a broad snapshot: firmware IDs/caps, mode/join state, filter and beacon state, EDCA, PM, HT, queue occupancy, link map state, BH state, WSM command state, and debug counters.
- `cw1200_counters_show()` fetches firmware MIB counters through `wsm_get_counters_table()`. `cw1200_debug_init()` creates the debugfs directory/files and stores `struct cw1200_debug_priv`.
- Depends on debugfs/seq_file plus many shared CW1200 fields, and on WSM getters exposed elsewhere.
- Integration role: operator-facing introspection for the shared core, especially useful for queue/BH/join state debugging.
- Risks/study notes: most reads are observational and lightly synchronized; expect snapshots rather than strictly atomic state. The file exposes how the driver interprets join modes, power-save mode, and queue/link maps.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/debug.h`
- Declares `struct cw1200_debug_priv` and lightweight inline accounting helpers used across the driver.
- The counters focus on TX/RX totals, aggregation, multi-TX frames, cache misses, alignment fixes, TTL GC events, bursts, and block-ack stats.
- Integration role: a low-overhead instrumentation layer consumed by `debug.c` and updated by queue/BH/TX paths.
- Study note: helpers assume `priv->debug` is valid; they are intended to be used after `cw1200_debug_init()`.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.c`
- Handles firmware bootstrap: hardware-type detection, silicon revision probing, DPLL setup, wakeup sequencing, bootloader-based firmware download, and final switch from register/queue access mode into message mode.
- `cw1200_load_firmware()` is the public entry point. It reads config registers, infers hardware type via `cw1200_get_hw_type()`, selects silicon revision, performs sanity checks, and then calls `cw1200_load_firmware_cw1200()` for supported devices.
- `cw1200_load_firmware_cw1200()` drives the bootloader FIFO protocol using APB/AHB/register helpers from `hwio.h`, requests the appropriate firmware blob, streams it in `DOWNLOAD_BLOCK_SIZE` chunks, and waits for `DOWNLOAD_SUCCESS`.
- Depends on `hwio.h`, `hwbus.h`, `bh.h`, firmware-loading APIs, and firmware/blob naming from `fwio.h`.
- Integration role: this file is the pre-mac80211 bring-up path required before WSM startup indications can appear and before `main.c` can register hardware.
- Risks/study notes: support is deliberately incomplete; CW1X60 detection exists, but firmware load explicitly fails for CW1160/1260. The flow is sensitive to exact register semantics and bootloader status polling.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.h`
- Declares firmware/SDD filenames and the firmware loader API.
- The public pieces are `cw1200_load_firmware()` and `cw1200_dpll_from_clk()`, plus two SDD TLV element IDs used by later SDD parsing.
- Integration role: shared constants linking `main.c`, `fwio.c`, and `sta.c` SDD handling.
- Study note: filename selection is runtime-conditional on hardware revision rather than compile-time configuration.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwbus.h`
- Defines the transport abstraction between the shared CW1200 core and bus-specific frontends.
- `struct hwbus_ops` is the key symbol: copy from/to I/O, lock/unlock, transfer alignment, and suspend power-management callback.
- Also exposes `cw1200_irq_handler()` and `__cw1200_irq_enable()` for transport IRQ plumbing.
- Integration role: SDIO and SPI instantiate this vtable; `hwio.c`, `fwio.c`, `bh.c`, and PM code consume it.
- Study note: the comment on `__cw1200_irq_enable()` matters because callers must already hold the bus lock.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.c`
- Implements low-level register and queue-mode data access on top of `hwbus_ops`, including address translation and retry logic.
- The core helpers are `cw1200_reg_read/write()`, `cw1200_data_read/write()`, `cw1200_indirect_read()`, `cw1200_apb_write()`, and `__cw1200_irq_enable()`. Internal helpers convert values to/from little-endian 16/32-bit register formats.
- `cw1200_data_read()`/`cw1200_data_write()` handle queue buffer IDs and limited retries, while `cw1200_indirect_read()` drives AHB/APB prefetch-style indirect access through shared register windows.
- Depends on register constants from `hwio.h`, transport hooks from `hwbus.h`, and shared state in `cw1200_common`.
- Integration role: this is the transport-neutral register/data I/O layer used by firmware load, BH RX/TX, and interrupt enable logic.
- Risks/study notes: alignment is enforced for larger buffers. Retry logic logs but does not escalate beyond returning the last error. Queue buffer IDs wrap differently for RX (`& 3`) and TX (`& 31`), matching device queue semantics.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/hwio.h`
- Central register map and low-level API header for CW1200 hardware access.
- Defines bootloader/download layout, silicon ID constants, register IDs, control/config bitfields, and inline wrappers for 16/32-bit register/APB/AHB reads and writes.
- Public APIs are the low-level I/O primitives declared at the bottom (`cw1200_data_*`, `cw1200_reg_*`, `cw1200_indirect_read()`, `cw1200_apb_write()`).
- Integration role: consumed by firmware loading, BH servicing, and transport-neutral register access code.
- Risks/study notes: `cw1200_reg_read_16()` masks with `0xfffff`, which is wider than 16 bits and looks suspicious. This header is the definitive source for queue-mode vs register-mode bit meanings.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/main.c`
- Common core bootstrap and mac80211 registration for the CW1200 driver family.
- Defines static rate tables, band/channel tables, TTL values, and the `ieee80211_ops` vector that dispatches into `sta.c`, `scan.c`, PM, and TX/RX logic.
- `cw1200_init_common()` allocates `ieee80211_hw`, initializes `cw1200_common`, workqueues, timers, queues, waitqueues, WSM buffers, HT/rate capabilities, and wiphy limits. `cw1200_core_probe()` then attaches transport hooks, starts BH, loads firmware, waits for startup, sets operational mode, and registers hardware.
- Depends heavily on mac80211/cfg80211 plus internal modules `txrx`, `hwbus`, `fwio`, `hwio`, `bh`, `sta`, `scan`, `debug`, and `pm`.
- Integration role: this is the shared “core driver” entry point used by both SDIO and SPI frontends.
- Risks/study notes: firmware startup is gated by a 3-second wait on `wsm_startup_done`. The DPLL lookup table in `cw1200_dpll_from_clk()` is transport-agnostic but critical for bring-up.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/pm.c`
- Implements CW1200 WoWLAN/suspend logic above the shared BH and WSM layers.
- Key responsibilities are stay-awake timer management, suspend eligibility (`cw1200_can_suspend()`), suspend state capture, filter programming for WoW, BH suspension/resumption, delayed-work cancellation/restoration, and legacy power-save mode switching during suspend.
- Depends on `sta.h`, `bh.h`, `hwbus.h`, `cw1200_common` PM fields, and several WSM filter/PM APIs.
- Integration role: this sits between mac80211 suspend hooks in `main.c`/transport drivers and the runtime worker/scan/join machinery.
- Risks/study notes: suspend correctness depends on many shared states (`scan.lock`, `conf_mutex`, `hw_bufs_used`, delayed works). `state->prev_ps_mode` is only explicitly set in one branch, so resume behavior is worth auditing when no PS-mode transition occurred.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/pm.h`
- Public PM interface for CW1200, with `struct cw1200_pm_state` and the WoW/awake APIs.
- Under `CONFIG_PM`, exports init/deinit, suspend/resume, suspend-check, and stay-awake helpers; otherwise only stub helpers remain.
- Integration role: included by the core, STA, queue GC, and transport suspend paths.
- Study note: `cw1200_pm_stay_awake()` is used as a coordination hint by non-PM code such as queue GC and scans.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/queue.c`
- Implements the driver’s O(1) TX queue subsystem with built-in item allocator, pending tracking, packet IDs, queue GC, and per-link occupancy accounting.
- Important abstractions are `cw1200_queue_item` (private), `cw1200_queue`, and `cw1200_queue_stats`. Public operations cover init/deinit, enqueue/dequeue, requeue, remove, lookup by packet ID, queue lock/unlock, timestamp extraction, and “is empty” checks.
- The queue encodes packet identity as queue generation + queue id + item generation + item id. This lets completion/requeue paths validate stale IDs.
- Depends on mac80211 queue stop/wake APIs, PM stay-awake logic, debug counters, and the shared queue/priv structs.
- Integration role: this is the software TX scheduler backing WSM TX selection, flush logic, direct probe work, and AP power-save buffering coordination.
- Risks/study notes: expired-item GC copies metadata with `kmemdup(..., GFP_ATOMIC)` and `BUG_ON(!gc_item)`, so low-memory GC can panic. Overfull detection intentionally stops mac80211 queues early to preserve transport headroom.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/queue.h`
- Declares the TX queue data structures and public queue API used across the driver.
- `struct cw1200_txpriv` carries firmware-facing metadata per enqueued frame: link IDs, TID, rate ID, and payload offset.
- Integration role: shared by TX/RX, STA, scan direct-probe handling, and queue management logic.
- Study note: `cw1200_queue_get_queue_id()` and `cw1200_queue_get_generation()` expose the packet-ID encoding expected by completion/requeue code.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/scan.c`
- Implements hardware scan orchestration, including split-channel scans, output-power adjustment per channel group, timeout handling, and a direct-probe workaround that reuses the scan engine for raw probe requests.
- `cw1200_hw_scan()` prepares a probe-request template and seeds `priv->scan`; `cw1200_scan_work()` groups compatible channels, selects foreground/background mode, and issues `wsm_scan()`. Completion/failure callbacks convert firmware events into delayed-work driven cleanup.
- Depends on mac80211 scan request types, WSM scan/template APIs, queue lookups for direct probe, PM stay-awake logic, and shared join/power-save state.
- Integration role: this is the cfg80211/mac80211 scan path and also a workaround path for probe transmission that needs firmware scan machinery.
- Risks/study notes: the code contains multiple firmware workaround comments, especially around joined STA scans and P2P monitor mode. Lock ordering (`scan.lock` plus `conf_mutex` plus TX lock) is central to understanding scan/join interactions.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/scan.h`
- Declares `struct cw1200_scan` and the scan/probe work APIs.
- The state object tracks the active request, current channel slice, SSID list, output power, status, in-progress flag, and delayed direct-probe workaround state.
- Integration role: embedded in `cw1200_common` and consumed by STA, PM, and scan callback paths.
- Study note: `probe_work` is not a generic TX path; it is explicitly a workaround for raw probe requests.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/sta.c`
- Largest behavioral file in this subset: implements most mac80211 operations, join/unjoin flow, association/BSS updates, key install/remove, AP-mode station/power-save handling, beacon/template management, SDD parsing, filtering, multicast buffering, and WSM event processing.
- Key public mac80211 entry points are `cw1200_start/stop`, interface add/remove/change, `cw1200_config`, `cw1200_bss_info_changed`, `cw1200_set_key`, `cw1200_conf_tx`, `cw1200_flush`, `cw1200_prepare_multicast`, `cw1200_sta_add/remove/notify`, `cw1200_set_tim`, and `cw1200_ampdu_action`.
- Important internal flows are `cw1200_setup_mac()` for SDD/configuration upload, `cw1200_do_join()` / `cw1200_do_unjoin()` for STA association state, `cw1200_update_filtering()` for RX/beacon/BSSID/multicast policy, and the AP helpers that upload beacon/PS-Poll/NULL templates and manage DTIM multicast delivery.
- Depends broadly on WSM command helpers, queue APIs, scan/PM/BH helpers, firmware/SDD constants, mac80211 management frame builders, and cfg80211 BSS lookup.
- Integration role: this file is the main policy layer between mac80211 state changes and firmware commands, spanning both STA and AP/P2P behavior.
- Risks/study notes: it is dense with firmware-specific workarounds and async work/timer interactions. SDD parsing is a simple TLV walk with only two element types recognized. Key programming packs multiple cipher formats directly into firmware structs, so structure layout compatibility matters.

## `sources/bpf-next/drivers/net/wireless/st/cw1200/sta.h`
- Declares the public STA/AP/mac80211-facing API for the CW1200 core plus several internal workers and callbacks.
- Groups interfaces into mac80211 operations, WSM callbacks/events, and internal helpers like `cw1200_setup_mac()`, join/unjoin workers, filtering/listening helpers, U-APSD setup, and AP multicast/TIM work.
- Integration role: the shared declaration surface used by `main.c`, `scan.c`, `pm.c`, and other core files.
- Study note: `cw1200_cqm_bssloss_sm()` is wrapped with `bss_loss_lock`, documenting that BSS-loss state transitions are expected to be serialized.
