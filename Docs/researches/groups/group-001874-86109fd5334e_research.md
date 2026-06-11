## `sources/bpf-next/drivers/hsi/clients/ssi_protocol.c`
- Purpose: implements the McSAAB SSI client protocol on top of HSI and exposes it as a Phonet netdevice. It bridges control/data HSI channels, performs boot/wake handshake, and packetizes Phonet traffic.
- Important symbols: `struct ssi_protocol` holds three state machines (`main_state`, `send_state`, `recv_state`), timers (`tx_wd`, `rx_wd`, `keep_alive`), preallocated command pool, TX queue, and channel IDs resolved by `hsi_get_channel_id_by_name()`. Protocol command encoding is defined by `SSIP_CMD`, `SSIP_BOOTINFO_*`, `SSIP_START_TRANS_CMD`, and state transitions are centralized in `ssip_set_rxstate()` / `ssip_set_txstate()`.
- Dependencies/integration: depends on HSI client APIs (`hsi_async_read/write`, `hsi_start_tx`, `hsi_stop_tx`, `hsi_claim_port`), Phonet/`net_device` APIs, and the controller-side exported wake-test hook `ssi_waketest()`. Exported helper APIs (`ssip_slave_get_master`, `ssip_slave_start_tx`, `ssip_slave_stop_tx`, `ssip_slave_running`, `ssip_reset_event`) let sibling HSI clients coordinate wake/TX ownership with the master protocol instance.
- Risks: heavy dependence on driver-internal invariants via `BUG_ON()` for command pool and SG layout; multiple `FIXME` markers around watchdog timing, padding, and wake-test workaround; endianness handling assumes modem and host match except for explicit Phonet length conversion; reset/error paths mix timers, workqueue, and queued HSI messages, so ordering bugs would be subtle.
- Study notes: `ssip_rxcmd_complete()` is the core command dispatcher; `ssip_pn_xmit()` plus `ssip_xmit()` is the TX pipeline; `ssip_rx_strans()` plus `ssip_rx_data_complete()` is the RX data path. Probe/remove are standard HSI client registration plus netdev setup.

## `sources/bpf-next/drivers/hsi/controllers/Kconfig`
- Purpose: build-time gate for OMAP SSI controller support.
- Important configuration: `CONFIG_OMAP_SSI` is `tristate`, depends on `HSI`, `OF`, `COMMON_CLK`, and either `ARCH_OMAP3` or `COMPILE_TEST`.
- Integration role: enables the platform driver pair built in this directory and therefore the HSI controller/port stack used by `ssi_protocol`.
- Risks/study notes: no sub-options here; if `OF` or clock support is absent the driver is unavailable even for test builds except via `COMPILE_TEST`.

## `sources/bpf-next/drivers/hsi/controllers/Makefile`
- Purpose: assembles the OMAP SSI controller module.
- Important configuration: `omap_ssi-objs` combines `omap_ssi_core.o` and `omap_ssi_port.o`; `obj-$(CONFIG_OMAP_SSI)` emits `omap_ssi.o`.
- Integration role: explicitly splits controller-global logic from per-port logic into one loadable unit.
- Study notes: useful when tracing symbol ownership: controller registration and global IRQ live in `omap_ssi_core.c`, port IRQ/PIO/DMA flow live in `omap_ssi_port.c`.

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi.h`
- Purpose: shared internal interface for OMAP SSI controller and port implementation.
- Important symbols: `struct omap_ssm_ctx` stores shadow TX/RX hardware configuration; `struct omap_ssi_port` owns per-port queues, wake-line state, PM-shadowed register state, and mapped SST/SSR regions; `struct omap_ssi_controller` owns SYS/GDD mappings, DMA tasklet state, clock notifier, and port array.
- Dependencies: tied to Linux HSI core types, platform devices, GPIO descriptors, interrupts, and MMIO. `omap_ssi_port_update_fclk()` and `ssi_port_pdriver` are cross-file linkage points.
- Integration role: this header is the internal ABI between `omap_ssi_core.c` and `omap_ssi_port.c`.
- Risks/study notes: many fields are shadow copies for runtime-PM restore and clock-rate changes, so stale shadow state would directly corrupt hardware reprogramming after suspend/resume or DVFS transitions.

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_core.c`
- Purpose: top-level OMAP SSI controller driver. It registers the HSI controller, maps SYS/GDD blocks, manages global DMA/GDD interrupt handling, runtime PM, debugfs, and child port creation from DT.
- Important symbols: `ssi_gdd_complete()` finalizes DMA transfers; `ssi_gdd_tasklet()` drains GDD IRQ status; `ssi_clk_event()` reacts to clock-rate changes by idling ports, updating divisors, and re-enabling wake IRQs; `ssi_probe()` creates the HSI controller and then instantiates `ti,omap3-ssi-port` children.
- Dependencies/integration: depends on the HSI core (`hsi_alloc_controller`, `hsi_register_controller`), platform/DT APIs, common clock notifier APIs, runtime PM, and the per-port driver exported as `ssi_port_pdriver`. The exported `ssi_waketest()` hook is consumed by the McSAAB client.
- Risks: clock notifier path disables per-port wake IRQs and forces pinctrl idle/default transitions, so timing/ordering bugs could stall active traffic; `clk_notifier_register()` return value is ignored; tasklet/IRQ path assumes runtime PM state is valid and only logs if not. The wake-test path is explicitly marked as temporary hack.
- Study notes: read `ssi_add_controller()` for resource lifetime, `ssi_hw_init()` for initial register programming, and `ssi_remove_ports()` for DT child teardown behavior.

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_port.c`
- Purpose: per-port OMAP SSI implementation handling async HSI transfers, PIO and DMA submission/completion, wake-line IRQs, per-port runtime PM, error recovery, and client-visible port methods.
- Important symbols: `ssi_async()` is the entry point wired into `hsi_port`; `ssi_start_dma()` and `ssi_start_pio()` choose transfer mechanism; `ssi_pio_thread()` handles per-port status interrupts; `ssi_wake_thread()` converts CAWAKE GPIO edges into `HSI_EVENT_START_RX/STOP_RX`; `ssi_setup()`, `ssi_flush()`, `ssi_release()`, `ssi_start_tx()`, `ssi_stop_tx()` are the port operations registered in probe.
- Dependencies/integration: consumes controller-global structures from `omap_ssi.h`, hardware register macros from `omap_ssi_regs.h`, runtime PM, GPIO/pinctrl, and HSI core callbacks/events. Client drivers like `ssi_protocol` interact with this file only through generic HSI APIs.
- Risks: SG support is intentionally incomplete (`msg->sgt.nents > 1` returns `-ENOSYS`), so higher layers must flatten transfers; queue/error cleanup paths manipulate IRQ masks, runtime-PM refs, DMA state, and callback invocation under mixed lock contexts; several wake-test branches are marked as hacks. `ssi_transfer()` retries until success or callback-driven removal, so broken start conditions can churn.
- Study notes: good reading order is `ssi_async()` -> `ssi_start_transfer()` -> `ssi_start_dma`/`ssi_start_pio`, then `ssi_pio_complete()`/`ssi_gdd_complete()` from the core file. Suspend/resume relies on shadow state in `omap_ssi_port`.

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_regs.h`
- Purpose: hardware register map and bit definitions for OMAP SSI SYS, SST, SSR, and GDD blocks.
- Important symbols: register offsets such as `SSI_MPU_STATUS_REG`, `SSI_WAKE_REG`, `SSI_SST_*`, `SSI_SSR_*`, `SSI_GDD_*`; protocol-critical flags include `SSI_DATAACCEPT`, `SSI_DATAAVAILABLE`, `SSI_BREAKDETECTED`, `SSI_ERROROCCURED`, DMA `SSI_CCR_ENABLE`, and clock gating `SSI_CLK_AUTOGATING_ON`.
- Integration role: this is the MMIO contract used by both controller and port drivers; it is the hardware-facing ABI in this subset.
- Risks/study notes: many macros encode packed address arithmetic (`port`, `irq`, `channel`), so misuse silently targets wrong registers. The divisor, frame size, and mode constants are central to understanding suspend/resume restore and transfer start logic.

## `sources/bpf-next/drivers/hsi/hsi_boardinfo.c`
- Purpose: board-file registration helper for statically declared HSI clients.
- Important symbols: global `hsi_board_list` and `hsi_register_board_info()`, which copies an array of `struct hsi_board_info` into internal `struct hsi_cl_info` nodes.
- Dependencies/integration: used by the HSI core to populate clients in `hsi_scan_board_info()` once controllers/ports are registered.
- Risks/study notes: append-only initialization path, no unregister counterpart here. The code is intentionally minimal: allocation plus list population.

## `sources/bpf-next/drivers/hsi/hsi_core.c`
- Purpose: core HSI bus/framework implementation. It defines the `hsi` bus, allocates controllers/ports/messages, registers controllers and client drivers, parses DT HSI clients, and mediates async transfer, port claim, and event APIs.
- Important symbols: bus plumbing (`hsi_bus_type`, `hsi_bus_match`, `modalias`), object lifecycle (`hsi_alloc_controller`, `hsi_put_controller`, `hsi_alloc_msg`, `hsi_free_msg`), port ownership/event APIs (`hsi_claim_port`, `hsi_release_port`, `hsi_register_port_event`, `hsi_event`), and DT helpers (`hsi_add_clients_from_dt`, `hsi_get_channel_id_by_name`).
- Dependencies/integration: controller drivers provide per-port ops through `struct hsi_port`; client drivers register with `hsi_register_client_driver`; board-file and DT enumeration both feed client creation. `ssi_protocol` and `omap_ssi_*` sit directly on this framework.
- Risks: `hsi_get_channel_id_by_name()` assumes `channel.name` is non-NULL and uses `strcmp()` directly; DT parsing hardcodes accepted strings for mode/flow/arbitration; client registration paths duplicate channel arrays and rely on device core release callbacks for cleanup. Some APIs can call completion synchronously, so callers must be re-entrant-safe.
- Study notes: `hsi_async()` is the narrow waist between clients and controllers. `hsi_add_client_from_dt()` shows the DT ABI for HSI consumers, including channel name/id arrays and mode/speed properties.

## `sources/bpf-next/drivers/hsi/hsi_core.h`
- Purpose: internal HSI core header for board-info bookkeeping.
- Important symbols: `struct hsi_cl_info` wraps `struct hsi_board_info` with a list node; exports `hsi_board_list` for internal framework use.
- Integration role: private glue between `hsi_boardinfo.c` and `hsi_core.c`.
- Study notes: intentionally tiny; it marks the separation between public `<linux/hsi/hsi.h>` APIs and framework-internal data.

## `sources/bpf-next/drivers/hte/Kconfig`
- Purpose: build-time configuration for the Hardware Timestamping Engine framework and Tegra provider/test drivers.
- Important configuration: `CONFIG_HTE` enables the framework; `CONFIG_HTE_TEGRA194` builds the Tegra provider and depends on `GPIOLIB`; `CONFIG_HTE_TEGRA194_TEST` builds the sample consumer and depends on the provider or `COMPILE_TEST`.
- Integration role: splits subsystem core from provider and sample consumer.
- Study notes: despite the symbol names, the provider source supports Tegra194/234/264 variants via DT match data.

## `sources/bpf-next/drivers/hte/Makefile`
- Purpose: build rules for HTE core, Tegra provider, and Tegra sample consumer.
- Important configuration: `hte.o` under `CONFIG_HTE`, `hte-tegra194.o` under `CONFIG_HTE_TEGRA194`, and `hte-tegra194-test.o` under `CONFIG_HTE_TEGRA194_TEST`.
- Integration role: separates framework, provider, and test-consumer objects cleanly.
- Study notes: filename `hte-tegra194.c` is historical; it covers multiple SoCs.

## `sources/bpf-next/drivers/hte/hte-tegra194-test.c`
- Purpose: sample HTE consumer driver showing how to request timestamps for a GPIO line and a LIC IRQ line, then log callback results.
- Important symbols: singleton `hte` struct stores GPIOs, IRQ, descriptor array, and timer; `process_hw_ts()` prints timestamp events; `tegra_hte_test_probe()` sets up GPIOs, requests a rising-edge IRQ on the input, counts DT timestamp entries with `of_hte_req_count()`, initializes descriptors via `hte_init_line_attr()`, binds them with `hte_ts_get()`, and requests timestamps with `devm_hte_request_ts_ns()`.
- Dependencies/integration: uses generic HTE consumer APIs plus GPIO descriptor/IRQ APIs. DT drives line selection through `timestamps` and `timestamp-names`.
- Risks: global singleton means only one instance is really supported; cleanup only frees GPIO IRQ/GPIOs/timer and relies on devm for HTE requests; first descriptor relies on IRQ request side effects to define edge flags rather than setting them explicitly here.
- Study notes: this file is the clearest consumer-side example for the HTE API flow: `hte_init_line_attr()` -> `hte_ts_get()` -> `devm_hte_request_ts_ns()`.

## `sources/bpf-next/drivers/hte/hte-tegra194.c`
- Purpose: Tegra HTE provider driver for GPIO and LIC timestamp sources across Tegra194/234/264. It registers an `hte_chip`, translates consumer line IDs into hardware slice/bit IDs, services the hardware FIFO, and preserves enable state across suspend/resume.
- Important symbols: SoC-specific `tegra_hte_data` tables define line maps, slice counts, and timestamp clock rates; `tegra_hte_line_xlate()` handles both global-GPIO-number and DT-phandle translations; `tegra_hte_request()` / `tegra_hte_release()` integrate optional GPIO HW timestamp enable/disable; `tegra_hte_read_fifo()` converts hardware FIFO entries into `struct hte_ts_data` and pushes them with `hte_push_ts_ns()`.
- Dependencies/integration: depends on the HTE core (`devm_hte_register_chip`, `hte_push_ts_ns`), GPIO core (`gpiod_enable_hw_timestamp_ns`, `gpio_device_find_by_*`), platform/DT APIs, and provider-specific MMIO/IRQ resources.
- Risks: line mapping tables are hardware ABI and easy to get wrong; provider refuses enable/disable while per-slice suspend flag is set; FIFO timestamp conversion assumes timestamp period is power-of-two nanoseconds and uses `ctz()` shift instead of division. GPIO-provider matching differs between Tegra194 and later variants and can defer probe if the GPIO controller is not ready.
- Study notes: read `tegra_hte_line_xlate()` carefully; it is the key to understanding how consumer-visible IDs become provider-visible `line_id`. `tegra_hte_suspend_late()` / `resume_early()` save/restore per-slice enable registers, not queued timestamps.

## `sources/bpf-next/drivers/hte/hte.c`
- Purpose: HTE subsystem core. It manages provider registration, consumer timestamp descriptor lifecycle, callback dispatch, enable/disable state, DT lookup, and debugfs accounting.
- Important symbols: `struct hte_device` owns one provider and a flex-array of `struct hte_ts_info`; `hte_ts_get()` binds a consumer descriptor to a provider line after DT/platform translation; `hte_request_ts_ns()` / `hte_ts_put()` allocate and release active timestamp delivery; `hte_push_ts_ns()` is the provider-to-core ingress path that sequences callbacks and optional secondary workqueue callbacks.
- Dependencies/integration: providers must implement `struct hte_ops` and call `devm_hte_register_chip()`; consumers use `hte_init_line_attr()`, `hte_ts_get()`, `hte_request_ts_ns()` or the devm wrapper. DT consumers use `timestamps` and `timestamp-names`.
- Risks: provider matching for platform consumers depends on `match_from_linedata`; `hte_ts_put()` can flush queued secondary callback work and therefore is explicitly sleepable; the code assumes provider `chip->nlines` is stable and uses it to index the flex-array directly. State is tracked by bitflags rather than refcounts, so misuse of request/register/disable order returns `-EUSERS`/`-EINVAL`.
- Study notes: `hte_bind_ts_info_locked()` and `__hte_req_ts()` are the two phases of consumer setup: reserve a line, then activate it. Debugfs is per-provider and per-line, exposing requested count and dropped timestamps.

## `sources/bpf-next/drivers/hv/Kconfig`
- Purpose: build-time menu for Hyper-V guest, VMBus, utilities, ballooning, root-partition, and VTL support.
- Important configuration: `CONFIG_HYPERV` is the root switch; `CONFIG_HYPERV_VMBUS` defaults to `HYPERV`; `CONFIG_MSHV_ROOT` and `CONFIG_MSHV_VTL` gate root/VTL-specific drivers with strict architecture and page-size constraints.
- Integration role: controls which Hyper-V subsystems in `drivers/hv` are built, including `channel.c` as part of `hv_vmbus`.
- Study notes: comments encode several ABI assumptions, especially 4K page requirement for `MSHV_ROOT` and VTL mode incompatibilities.

## `sources/bpf-next/drivers/hv/Makefile`
- Purpose: object composition for Hyper-V subsystems.
- Important configuration: `hv_vmbus-y` includes `channel.o`; `hv_utils`, `hv_balloon`, `mshv_root`, and `mshv_vtl` are separate modules/objects; `hv_common.o` is always built when `CONFIG_HYPERV=y/m` rules select it.
- Integration role: shows that `channel.c` is part of the VMBus core object, alongside connection management and ring buffer code.
- Study notes: conditional additions (`hv_debugfs.o`, `mshv_debugfs.o`, `mshv_trace.o`) clarify where optional observability hooks live.

## `sources/bpf-next/drivers/hv/channel.c`
- Purpose: core Hyper-V VMBus channel transport logic: ring allocation/open/close, GPADL establishment/teardown, channel retargeting, event signaling, packet send/receive helpers, and request-ID tracking.
- Important symbols: GPADL helpers (`hv_gpadl_size`, `hv_ring_gpadl_send_hvpgoffset`, `hv_gpadl_hvpfn`, `create_gpadl_header`, `__vmbus_establish_gpadl`, `vmbus_teardown_gpadl`) encode the Hyper-V memory layout contract; channel lifecycle is centered on `vmbus_alloc_ring()`, `__vmbus_open()`, `vmbus_open()`, `vmbus_close_internal()`, and `vmbus_disconnect_ring()`; request tracking uses `vmbus_alloc_requestor()`, `vmbus_next_request_id()`, and `vmbus_request_addr_match()`.
- Dependencies/integration: relies on global `vmbus_connection`, Hyper-V message posting/completion infrastructure, `hv_ringbuffer_*` helpers, page encryption state APIs (`set_memory_decrypted/encrypted`), tasklets, and protocol structs from `hyperv_vmbus.h`.
- Risks: CoCo/host-visibility handling intentionally leaks memory if reencryption state is uncertain; open/close paths interleave host protocol messages, completion waits, ring init, and rescind handling, so failure unwinding is complex; requestor IDs reserve 0 and use a freelist-in-array plus bitmap, which is efficient but easy to misuse if `rqstor_size` is unset. GPADL size math is Hyper-V-page-based and differs from guest page layout for rings.
- Study notes: if studying protocol details, start with GPADL helpers and `__vmbus_open()`. If studying guest driver APIs, the stable surface is `vmbus_open/close`, `vmbus_sendpacket*`, `vmbus_recvpacket*`, and request-ID helpers.
