## `sources/bpf-next/drivers/usb/host/ohci-hcd.c`
- Core OHCI host-controller implementation: initializes controller state, starts/stops hardware, handles IRQs, enqueues/dequeues URBs, manages shutdown/restart/suspend/resume, and publishes the generic `hc_driver` template used by bus-glue drivers.
- Important symbols/config: `number_of_tds()`, `ohci_urb_enqueue()/dequeue()`, `ohci_init()`, `ohci_run()`, `ohci_irq()`, `io_watchdog_func()`, `ohci_stop()`, `ohci_restart()`, `ohci_suspend()/resume()`, `ohci_init_driver()`; module params `distrust_firmware` and `no_handshake`; timing constants `STATECHANGE_DELAY`, `IO_WATCHDOG_DELAY`; conditional `IR_DISABLE`, `IRQ_NOTMINE`, many `CONFIG_*` gated subdrivers.
- Dependencies/integration: pulls in `ohci.h`, `pci-quirks.h`, and directly includes `ohci-hub.c`, `ohci-dbg.c`, `ohci-mem.c`, `ohci-q.c`, so this file is the compilation hub for core scheduling, memory, root-hub, and debug logic. Risks/study notes: heavy lock/IRQ ordering, mixed shutdown/error paths, hardware-quirk branches, and watchdog-based recovery for missing done-queue updates are the main correctness hotspots.

## `sources/bpf-next/drivers/usb/host/ohci-hub.c`
- Implements OHCI root-hub behavior: suspend/resume/autostop policy, hub status bitmap generation, hub descriptor synthesis, port reset sequencing, and standard `hub_control` request handling.
- Important symbols/config: `OHCI_SCHED_ENABLES`, `ohci_rh_suspend()`, `ohci_rh_resume()`, `ohci_root_hub_state_changes()`, `ohci_hub_status_data()`, `ohci_hub_control()`, `root_port_reset()`, optional `ohci_start_port_reset` under `CONFIG_USB_OTG`, and PM-gated logic under `CONFIG_PM`.
- Dependencies/integration: relies on core helpers from `ohci.h` plus `update_done_list()`/`ohci_work()` from queue logic; exposed through `hc_driver.hub_status_data`, `hub_control`, `bus_suspend`, `bus_resume`, and `start_port_reset`. Risks/study notes: subtle RHSC polling/interrupt re-enable rules, autostop state transitions, and reset timing (`PORT_RESET_MSEC`, `PORT_RESET_HW_MSEC`) are likely sources of regressions.

## `sources/bpf-next/drivers/usb/host/ohci-mem.c`
- Owns low-level OHCI memory lifecycle: controller-private init, DMA pool setup/teardown, and ED/TD allocation/free plus TD DMA reverse lookup.
- Important symbols/config: `ohci_hcd_init()`, `ohci_mem_init()`, `ohci_mem_cleanup()`, `dma_to_td()`, `td_alloc()/td_free()`, `ed_alloc()/ed_free()`; supports either `dma_pool_*` or `gen_pool_*` via `usb_hcd.localmem_pool`.
- Dependencies/integration: uses structures and hash layout from `ohci.h`; called from core init/stop and from queue code whenever URBs allocate TDs or endpoints allocate EDs. Risks/study notes: the TD hash must stay consistent with queue completion paths, and the local-memory-vs-DMA-pool split is ABI-relevant for platforms with bounce/local RAM constraints.

## `sources/bpf-next/drivers/usb/host/ohci-nxp.c`
- Bus-glue driver for NXP/LPC32xx OHCI hardware, including external ISP1301 transceiver bring-up and host/VBUS control.
- Important symbols/config: `isp1301_configure_lpc32xx()`, `isp1301_vbus_on/off()`, `ohci_nxp_start_hc()/stop_hc()`, `ohci_hcd_nxp_probe()/remove()`, OF match `"nxp,ohci-nxp"`, global `isp1301_i2c_client`.
- Dependencies/integration: depends on I2C ISP1301 helpers, platform resources, clocks, `ohci_init_driver()`, and generic OHCI HCD add/remove flow. Risks/study notes: global transceiver client state is non-reentrant, raw `ioremap()` of fixed config registers is platform-specific, and suspend/resume is explicitly absent.

## `sources/bpf-next/drivers/usb/host/ohci-omap.c`
- OMAP-specific bus glue that layers clock/power/transceiver setup and optional OTG/HNP behavior around the generic OHCI core.
- Important symbols/config: private `struct ohci_omap_priv`, `omap_ohci_clock_power()`, `start_hnp()`, `ohci_omap_reset()`, probe/remove, PM hooks, and `omap_overrides` overriding `.reset` plus `extra_priv_size`; uses platform data `struct omap_usb_config`.
- Dependencies/integration: consumes OMAP clocks, GPIOs, OTG PHY APIs, platform data callbacks (`ocpi_enable`, `lb_reset`, `transceiver_power`), then delegates to `ohci_setup()`/`usb_add_hcd()`. Risks/study notes: strong dependence on legacy machine checks and platform callbacks, plus clock/PHY ordering and board-specific root-hub power tweaks.

## `sources/bpf-next/drivers/usb/host/ohci-pci.c`
- PCI bus glue and quirk layer for generic OHCI PCI devices.
- Important symbols/config: quirk handlers (`ohci_quirk_amd756`, `_ns`, `_zfmicro`, `_toshiba_scc`, `_nec`, `_amd700`, `_loongson`, `_qemu`), quirk table `ohci_pci_quirks[]`, `ohci_pci_reset()`, PCI IDs, and PM resume wrapper `ohci_pci_resume()`.
- Dependencies/integration: uses `pci-quirks.h`, PCI core registration, and generic `usb_hcd_pci_probe/remove/shutdown`; `ohci_pci_reset()` runs quirks before `ohci_setup()`. Risks/study notes: quirks materially change MMIO endianness, register offsets, suspend behavior, interrupt recovery, and AMD prefetch/PLL handling, so this file is central for platform-specific behavioral divergence.

## `sources/bpf-next/drivers/usb/host/ohci-platform.c`
- Generic platform-driver wrapper for OHCI controllers described by platform data or DT.
- Important symbols/config: private `struct ohci_platform_priv`, default power callbacks `ohci_platform_power_on/off()`, `platform_overrides`, `ohci_platform_probe()/remove()`, PM suspend/resume/restore, OF properties such as `big-endian-regs`, `big-endian-desc`, `big-endian`, `no-big-frame-no`, `remote-wakeup-connected`, and `num-ports`.
- Dependencies/integration: wires clocks, reset controls, runtime PM, DT parsing, `usb_ohci_pdata`, and generic `ohci_init_driver()`/`usb_add_hcd()`. Risks/study notes: this is the main generic DT entry point, so endianness flags and reset/power sequencing are especially important; compile-time BE Kconfig checks guard against invalid DT/runtime combinations.

## `sources/bpf-next/drivers/usb/host/ohci-ppc-of.c`
- PowerPC OF-platform glue with a custom static `hc_driver` rather than override-based composition.
- Important symbols/config: `ohci_ppc_of_start()`, `ohci_ppc_of_hc_driver`, OF probe/remove, big-endian detection from compatibles `"ohci-bigendian"` / `"ohci-be"` / `"ohci-le"`, and special 440epx EHCI coexistence workaround after failed `usb_add_hcd()`.
- Dependencies/integration: uses OF address/IRQ helpers, generic core entry points (`ohci_init`, `ohci_run`, `ohci_stop`, hub/queue hooks), and PPC-specific BE flags. Risks/study notes: unlike most glue drivers it bypasses `ohci_init_driver()`, and the EHCI interaction workaround plus explicit IRQ mapping/disposal are worth tracing.

## `sources/bpf-next/drivers/usb/host/ohci-ps3.c`
- PS3 system-bus OHCI driver, handling hypervisor device open/close, DMA/MMIO region setup, IRQ binding, and PS3-specific root-hub init quirks.
- Important symbols/config: `ps3_ohci_hc_reset()`, `ps3_ohci_hc_start()`, `ps3_ohci_hc_driver`, `ps3_ohci_probe()/remove()`, and conditional registration via `firmware_has_feature(FW_FEATURE_PS3_LV1)`.
- Dependencies/integration: depends on PS3 firmware/bus APIs, uses `OHCI_QUIRK_BE_MMIO`, and manually builds the HCD instead of using the generic override helper. Risks/study notes: multi-step error unwinding across HV, DMA, MMIO, IRQ, and HCD setup is complex; root-hub register preprogramming before `ohci_run()` is PS3-specific behavior to preserve.

## `sources/bpf-next/drivers/usb/host/ohci-pxa27x.c`
- PXA27x/PXA3x glue that programs SoC-specific host registers, power-management mode, and per-port VBUS regulators while delegating transfer scheduling to generic OHCI code.
- Important symbols/config: register block macros (`UHCHR`, `UHCRHDA`, etc.), private `struct pxa27x_ohci`, `pxa27x_ohci_select_pmm()`, `pxa27x_ohci_set_vbus_power()`, `pxa27x_ohci_hub_control()`, `pxa27x_setup_hc()/reset_hc()/start_hc()/stop_hc()`, DT parser `ohci_pxa_of_init()`, and PM hooks.
- Dependencies/integration: consumes `struct pxaohci_platform_data`, optional DT-derived platform data, regulators, clocks, and overrides generic `hub_control` at init time. Risks/study notes: this file mixes OHCI-generic root-hub logic with SoC-local power control, and explicitly overrides `ohci->num_ports = 3` because hardware reports `NDP` incorrectly.

## `sources/bpf-next/drivers/usb/host/ohci-q.c`
- Core software scheduler/completion engine for endpoint descriptors (EDs), transfer descriptors (TDs), URB submission, done-list processing, and unlink cleanup.
- Important symbols/config: `urb_free_priv()`, `finish_urb()`, `balance()`, `periodic_link()/unlink()`, `ed_schedule()/deschedule()/get()/start_ed_unlink()`, `td_fill()`, `td_submit_urb()`, `td_done()`, `ed_halted()`, `update_done_list()`, `finish_unlinks()`, `takeback_td()`, `process_done_list()`, `ohci_work()`.
- Dependencies/integration: depends on `ohci.h` types and memory allocators from `ohci-mem.c`; called from enqueue/dequeue, IRQ, hub suspend paths, and watchdog logic. Risks/study notes: this is the hardest correctness surface: list shadowing vs hardware pointers, toggle preservation, unlink races, periodic bandwidth accounting, and single-threaded `ohci_work()` restart logic.

## `sources/bpf-next/drivers/usb/host/ohci-s3c2410.c`
- Samsung S3C2410 glue adding board-controlled port power and over-current reporting on top of generic OHCI behavior.
- Important symbols/config: platform callbacks via `struct s3c2410_hcd_info`, `s3c2410_start_hc()/stop_hc()`, custom `ohci_s3c2410_hub_status_data()` and `ohci_s3c2410_hub_control()`, `s3c2410_hcd_oc()`, and PM hooks.
- Dependencies/integration: uses two clocks, platform power/OC callbacks, and modifies the generic `hc_driver` after `ohci_init_driver()` to override hub methods. Risks/study notes: global `clk`/`usb_clk` storage is awkward, over-current state is partly software-synthesized rather than controller-derived, and the hub descriptor/status are intentionally postprocessed.

## `sources/bpf-next/drivers/usb/host/ohci-sa1111.c`
- SA-1111 bus glue with SoC reset/clock sequencing and a local-memory workaround for SA-1111 DMA/SDRAM errata.
- Important symbols/config: SA-1111 register macros (`USB_STATUS`, `USB_RESET`, flags), `ohci_sa1111_reset()/start()`, `sa1111_start_hc()/stop_hc()`, probe/remove/shutdown, and use of `usb_hcd_setup_local_mem(..., SZ_64K)`.
- Dependencies/integration: depends on SA-1111 bus APIs and generic OHCI core; static `hc_driver` mirrors the common operations table. Risks/study notes: the bounce/local memory setup is the key ABI/data-path detail here, and shutdown explicitly coordinates core shutdown with device clock/reset state.

## `sources/bpf-next/drivers/usb/host/ohci-sm501.c`
- SM501 bus glue using SM501 local memory for USB DMA and controlling SM501 power/interrupt mask registers.
- Important symbols/config: `ohci_sm501_init()/start()`, `ohci_sm501_hc_driver`, probe/remove, PM hooks, `usb_hcd_setup_local_mem()` with SM501 local memory resource, and `sm501_unit_power()` / `sm501_modify_reg()`.
- Dependencies/integration: manual resource reservation/ioremap, generic OHCI start/stop paths, and SM501-specific gate/IRQ management. Risks/study notes: local-memory behavior is essential here, because generic kernel buffers may need copying into controller-visible memory; power is enabled only after successful `usb_add_hcd()`.

## `sources/bpf-next/drivers/usb/host/ohci-spear.c`
- Minimal SPEAr platform glue that mostly supplies clock enable/disable around a generic OHCI HCD instance.
- Important symbols/config: private `struct spear_ohci`, probe/remove, PM suspend/resume, OF match `"st,spear600-ohci"`, and `spear_overrides` for `extra_priv_size`.
- Dependencies/integration: DT DMA mask coercion, one clock, `ohci_init_driver()`, `usb_add_hcd()`, and generic resume/suspend core helpers. Risks/study notes: simple by design; the main things to verify are clock lifetime around PM and reliance on default generic reset/start handlers.

## `sources/bpf-next/drivers/usb/host/ohci-st.c`
- STMicroelectronics-specific platform glue with resets, multiple clocks, optional fixed 48 MHz clock programming, and PHY power control.
- Important symbols/config: private `struct st_ohci_platform_priv`, `st_ohci_platform_power_on/off()`, probe/remove, PM ops, OF match `"st,st-ohci-300x"`, and override table setting product description plus private storage size.
- Dependencies/integration: combines reset-control, PHY framework, OF clocks, `usb_ohci_pdata` defaults, and generic OHCI runtime. Risks/study notes: sequencing is strict here: deassert power/reset, optionally set `clk48`, enable clocks, `phy_init/power_on`; power-off reverses that and is the main failure-path study target.

## `sources/bpf-next/drivers/usb/host/ohci.h`
- Shared ABI/internal contract for the whole OHCI subsystem: hardware descriptor layouts, register definitions, quirk flags, controller state, endian conversion helpers, and exported core function declarations.
- Important symbols/config: `struct ed`, `struct td`, `struct ohci_hcca`, `struct ohci_regs`, `struct ohci_hcd`, `urb_priv_t`, condition-code mappings `cc_to_error[]`, quirk flags (`OHCI_QUIRK_*`), endian helpers (`ohci_readl/writel`, `cpu_to_hc*`, `hc*_to_cpu`), frame-number helpers, root-hub accessors, and `struct ohci_driver_overrides`.
- Dependencies/integration: every source file here depends on this header for data layout and MMIO/descriptor endianness behavior; compile-time `CONFIG_USB_OHCI_*` options directly shape runtime semantics. Risks/study notes: this file defines the low-level invariants; descriptor alignment, `TD_MASK`/`ED_MASK`, endian-switching, `OHCI_QUIRK_FRAME_NO`, and state/list fields in `struct ohci_hcd` are the key foundations to understand before reading queue or bus-glue logic.
