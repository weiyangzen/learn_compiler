## `sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.c`
- Purpose: MediaTek SSUSB device-side QMU implementation. Manages a ring of GPD descriptors, programs queue start/current addresses, starts/stops TX/RX queues, and handles QMU done/exception interrupts.
- Important symbols:
  - Descriptor bit helpers: `GPD_FLAGS_*`, `GPD_RX_BUF_LEN*`, `GPD_DATA_LEN*`, `GPD_EXT_*`.
  - Ring helpers: `gpd_dma_to_virt()`, `gpd_virt_to_dma()`, `gpd_ring_init()`, `advance_enq_gpd()`, `advance_deq_gpd()`, `gpd_ring_empty()`.
  - Queue lifecycle: `mtu3_gpd_ring_alloc/free()`, `mtu3_prepare_transfer()`, `mtu3_insert_gpd()`, `mtu3_qmu_start/stop/resume/flush()`.
  - ISR path: `qmu_done_tx/rx()`, `qmu_exception_isr()`, `mtu3_qmu_isr()`.
- Dependencies/integration:
  - Uses DMA pools (`dma_pool_zalloc/free`) and MMIO helpers from `mtu3.h`.
  - Uses `mtu->gen2cp` to select alternate descriptor field layouts.
  - Completes gadget requests via `next_request()` and `mtu3_req_complete()`.
  - Emits tracepoints from `mtu3_trace.h`.
- Risks:
  - `qmu_done_tx/rx()` trust the request queue and GPD ring to stay aligned; mismatch only logs and breaks processing.
  - `gpd_dma_to_virt()` can return `NULL`; some callers do not check before dereferencing.
  - ZLP handling is hardware-generation-specific and intentionally abuses length-error IRQ on old SoCs.
  - Memory ordering is critical: `mb()` before setting `HWO`.
- Study notes:
  - Ring keeps one descriptor reserved to simplify enqueue/full detection.
  - RX errors mark request `-EAGAIN`, set `BPS|HWO`, then resume QMU so completion IRQ can drain it.
  - TX/RX start paths differ materially in ZLP and error-mask programming.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_qmu.h`
- Purpose: Public QMU constants and function prototypes for the MTU3 driver.
- Important symbols:
  - Ring sizing: `MAX_GPD_NUM`, `QMU_GPD_SIZE`, `QMU_GPD_RING_SIZE`.
  - Buffer limits: `GPD_BUF_SIZE`, `GPD_BUF_SIZE_EL`.
  - API surface: queue control, GPD insertion/preparation, ring alloc/free, ISR/init/exit.
- Dependencies/integration:
  - Header assumes `struct qmu_gpd`, `struct mtu3_ep`, `struct mtu3_request`, and `struct mtu3` are defined elsewhere.
  - Used by MTU3 core/device endpoint logic to drive QMU.
- Risks:
  - Buffer-size constants are policy-critical for callers; mismatch with hardware generation would break descriptor programming.
- Study notes:
  - Minimal header; most semantics live in `mtu3_qmu.c`.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_trace.c`
- Purpose: Defines tracepoint instances and provides a formatted debug-to-trace bridge.
- Important symbols:
  - `CREATE_TRACE_POINTS`
  - `mtu3_dbg_trace()`
- Dependencies/integration:
  - Includes `mtu3_debug.h` and `mtu3_trace.h`; `trace_mtu3_log()` comes from generated trace code.
  - Wraps varargs in `struct va_format` for trace transport.
- Risks:
  - None obvious; very small adapter.
- Study notes:
  - This file exists mainly to instantiate tracepoints declared in the header.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_trace.h`
- Purpose: Tracepoint definitions for MTU3 logs, interrupts, requests, GPDs, and endpoint state.
- Important symbols:
  - Events: `mtu3_log`, `mtu3_u3_ltssm_isr`, `mtu3_u2_common_isr`, `mtu3_qmu_isr`.
  - Event classes reused across call sites: `mtu3_log_setup`, `mtu3_log_request`, `mtu3_log_gpd`, `mtu3_log_ep`.
- Dependencies/integration:
  - Depends on MTU3 types from `mtu3.h` and Linux tracepoint machinery.
  - Included by runtime code and compiled via `define_trace.h`.
- Risks:
  - Trace payloads dereference live pointers like `mreq->gpd` and `gpd->dw*`; call sites must ensure valid objects.
- Study notes:
  - Good map of driver observability: request lifecycle, GPD lifecycle, endpoint enable/disable/halt, and QMU interrupt summaries.

## `sources/bpf-next/drivers/usb/musb/Kconfig`
- Purpose: Build-time configuration for Mentor Inventra MUSB core, role mode, glue layers, and DMA backend selection.
- Important configuration:
  - Top-level: `USB_MUSB_HDRC`.
  - Mode choice: `USB_MUSB_HOST`, `USB_MUSB_GADGET`, `USB_MUSB_DUAL_ROLE`.
  - Platform glue: `USB_MUSB_SUNXI`, `USB_MUSB_DA8XX`, `USB_MUSB_TUSB6010`, `USB_MUSB_OMAP2PLUS`, `USB_MUSB_DSPS`, `USB_MUSB_UX500`, `USB_MUSB_JZ4740`, `USB_MUSB_MEDIATEK`, `USB_MUSB_POLARFIRE_SOC`.
  - DMA: `MUSB_PIO_ONLY`, `USB_INVENTRA_DMA`, `USB_TI_CPPI41_DMA`, `USB_TUSB_OMAP_DMA`, `USB_UX500_DMA`.
- Dependencies/integration:
  - Encodes role/build constraints, e.g. gadget/dual-role require DMA support on several platforms.
  - Selects required PHY, role-switch, SRAM, DMA helpers per SoC.
- Risks:
  - Feature matrix is nontrivial; many source paths assume Kconfig guaranteed a matching DMA backend or role capability.
- Study notes:
  - `USB_MUSB_POLARFIRE_SOC` force-selects dual-role.
  - `USB_INVENTRA_DMA` covers OMAP2+, MediaTek, JZ4740, PolarFire.

## `sources/bpf-next/drivers/usb/musb/Makefile`
- Purpose: Object composition for the MUSB subsystem and its platform/DMA glue.
- Important symbols/configuration:
  - `CFLAGS_musb_trace.o := -I$(src)` for local trace header resolution.
  - Core aggregate: `musb_hdrc-y := musb_core.o musb_trace.o`.
  - Role-dependent objects appended via config concatenation.
  - Glue objects built independently from `musb_hdrc.o`.
- Dependencies/integration:
  - Mirrors Kconfig feature selection closely.
  - Adds DMA backend objects into `musb_hdrc` rather than separate modules.
- Risks:
  - The concatenated config pattern requires Kconfig mutual consistency; otherwise link composition gets odd.
- Study notes:
  - Useful overview of which files are core vs per-platform vs DMA backends.

## `sources/bpf-next/drivers/usb/musb/cppi_dma.h`
- Purpose: Shared type/constant definitions for TI CPPI and CPPI41 DMA backends.
- Important symbols:
  - Hardware state RAM layouts: `cppi_tx_stateram`, `cppi_rx_stateram`.
  - Descriptor format/flags: `struct cppi_descriptor`, `CPPI_*`.
  - Controller/channel structs: `cppi_channel`, `cppi`, `cppi41_dma_channel`.
- Dependencies/integration:
  - Bridges generic `musb_dma.h` abstractions and TI-specific DMA engines.
  - CPPI41 channel stores both generic `dma_channel` and Linux DMAEngine state (`dma_chan`, cookie).
- Risks:
  - Hardware-facing layouts and alignment are ABI-sensitive.
  - `cppi41_dma_channel` mixes transport state, endpoint binding, and workaround state (`usb_toggle`, `tx_zlp`).
- Study notes:
  - Header shows legacy CPPI and newer CPPI41 coexist under one interface family.

## `sources/bpf-next/drivers/usb/musb/da8xx.c`
- Purpose: DA8xx/OMAP-L1x MUSB glue layer, handling wrapper interrupts, PHY/clock setup, OTG polling, child-device registration, and optional CPPI41 DMA hookup.
- Important symbols:
  - Register definitions for DA8xx USB wrapper.
  - OTG polling timer `otg_timer()` and idle helper `da8xx_musb_try_idle()`.
  - IRQ handler `da8xx_musb_interrupt()`.
  - Platform ops `da8xx_ops`.
  - Probe/remove and PM ops.
- Dependencies/integration:
  - Wraps `musb-hdrc` as a child platform device using `musb_hdrc_platform_data`.
  - Depends on generic PHY, generic USB PHY registration, optional CPPI41 DMA controller creation.
  - Uses OF auxdata to populate `"cppi41-dmaengine"`.
- Risks:
  - OTG behavior relies on polling because hardware lacks adequate ID/VBUS signaling.
  - VBUS error handling uses timing-sensitive workarounds.
  - Runtime role/state logic is spread across timer and interrupt paths.
- Study notes:
  - `MUSB_PRESERVE_SESSION` and `MUSB_DA8XX` quirks are surfaced via platform ops.
  - `get_vbus_power()` converts optional regulator current limit into MUSB power units.

## `sources/bpf-next/drivers/usb/musb/jz4740.c`
- Purpose: Ingenic JZ4740/JZ4770 gadget-oriented glue layer with optional Inventra DMA and USB role-switch notification.
- Important symbols:
  - ISR `jz4740_musb_interrupt()` masks host-only bits because hardware is gadget-only.
  - Two FIFO configs/platform-data variants: `jz4740_*` and `jz4770_*`.
  - `jz4740_musb_role_switch_set()` maps role-switch events into PHY notifier events.
- Dependencies/integration:
  - Child `musb-hdrc` device is created from this glue driver.
  - Uses either generic PHY or USB PHY depending on DT/environment.
  - Role switch is exported through `usb_role_switch_register()`.
- Risks:
  - Comment says JZ4740 silicon does not implement OTG, yet role switch can emit host/device events; actual host support remains limited by core config.
  - Interrupt masking assumes undefined host IRQ bits must never leak upward.
- Study notes:
  - Sets `musb->dyn_fifo = true` because ConfigData register is absent.
  - `USB_MUSB_GADGET` Kconfig dependency matches gadget-centric implementation.

## `sources/bpf-next/drivers/usb/musb/mediatek.c`
- Purpose: MediaTek MUSB glue layer with bulk clock management, PHY/role switching, custom interrupt aggregation, and MediaTek-specific toggle register handling.
- Important symbols:
  - Wrapper regs: `USB_L1INTS`, `USB_L1INTM`, toggle registers.
  - Glue state struct `mtk_glue`.
  - Role-switch path: `mtk_otg_switch_set()`, `mtk_otg_switch_init()`.
  - IRQ path: `mtk_musb_interrupt()` plus `generic_interrupt()`.
  - Platform ops `mtk_musb_ops`.
- Dependencies/integration:
  - Registers generic `usb_phy`, gets `usb_phy` and generic PHY, then instantiates child `musb-hdrc`.
  - Uses runtime PM and bulk clocks.
  - Optional Inventra DMA via `musbhs_dma_controller_create_noirq`.
- Risks:
  - Error handling around role/PHY power transitions is thin; several `phy_power_on/off` calls ignore return values.
  - `mtk_musb_exit()` unconditionally calls `mtk_otg_switch_exit(glue)` even if port mode was not OTG.
  - Uses custom W1C interrupt clear helpers; wrong platform wiring would break ISR semantics.
- Study notes:
  - Toggle state is stored in dedicated MediaTek regs rather than standard CSR bits.
  - Mode selection can be overridden by Kconfig host/gadget-only builds despite DT `dr_mode`.

## `sources/bpf-next/drivers/usb/musb/mpfs.c`
- Purpose: Microchip PolarFire SoC MUSB glue layer with child-device creation, OTG polling, generic USB PHY registration, and optional Inventra DMA.
- Important symbols:
  - FIFO config `mpfs_musb_mode_cfg` and `mpfs_musb_hdrc_config`.
  - VBUS/session helper `mpfs_musb_set_vbus()`.
  - OTG timer and interrupt handler `mpfs_musb_interrupt()`.
  - Platform ops `mpfs_ops`.
- Dependencies/integration:
  - Creates `musb-hdrc` child device and synthetic `usb_phy`.
  - Uses `devm_usb_get_phy()` during `mpfs_musb_init()`.
  - Optional Inventra DMA backend via `musbhs_dma_controller_create`.
- Risks:
  - `mpfs_remove()` calls `usb_phy_generic_unregister(pdev)` instead of unregistering the stored PHY device; visible code suggests a likely bug.
  - OTG relies on polling, similar to DA8xx.
  - Clock/child/PHY teardown ordering needs care.
- Study notes:
  - Defaults missing `dr_mode` to OTG.
  - Uses 39-bit coherent DMA mask on child device.

## `sources/bpf-next/drivers/usb/musb/musb_core.c`
- Purpose: Main MUSB core driver: mode switching, FIFO/endpoint configuration, interrupt dispatch, DMA hookup, runtime PM/session tracking, sysfs controls, suspend/resume, and platform-driver lifecycle.
- Important symbols:
  - Core init/config: `musb_core_init()`, `ep_config_from_table()`, `ep_config_from_hw()`, `fifo_setup()`.
  - Mode helpers: `musb_set_host()`, `musb_set_peripheral()`.
  - IRQ flow: `musb_interrupt()`, `musb_stage0_irq()`, per-event handlers for resume/session/vbus/suspend/connect/disconnect/reset.
  - Lifecycle: `musb_start()`, `musb_stop()`, `musb_init_controller()`, `musb_probe/remove()`.
  - PM/runtime: `musb_pm_runtime_check_session()`, `musb_irq_work()`, suspend/resume/runtime_suspend/runtime_resume.
  - Sysfs attrs: `mode`, `vbus`, `srp`.
- Dependencies/integration:
  - Central consumer of `musb_platform_ops`, `musb_dma.h`, `musb_host`, `musb_gadget`, tracepoints, and optional PHY ULPI I/O ops.
  - Exports many symbols for platform glue and DMA backends.
- Risks:
  - Large state machine with platform callbacks, timers, and PM interactions; correctness depends on subtle sequencing.
  - Global function pointers `musb_readb/writeb/...` and DMA create/destroy hooks are process-wide, not per-instance.
  - `musb_phy_callback` is also global; multi-instance behavior could be fragile.
  - FIFO mode/module param and dynamic endpoint config are easy to misconfigure.
- Study notes:
  - PM/runtime session tracking includes explicit quirks for suspicious `DEVCTL` states.
  - Babble recovery may re-run FIFO configuration because endpoint config can be lost.
  - Child glue drivers largely exist to feed this file a correct `musb_platform_ops` and resources bundle.

## `sources/bpf-next/drivers/usb/musb/musb_core.h`
- Purpose: Core public definitions for MUSB driver internals: platform ops, controller/endpoint structs, state helpers, and inline wrappers.
- Important symbols:
  - `struct musb_platform_ops` defines the glue contract.
  - `struct musb_hw_ep`, `struct musb`, context structs, quirk bits.
  - State/mode macros: `MUSB_HST_MODE`, `MUSB_DEV_MODE`, `is_host_active`, `is_peripheral_active`.
  - Inline platform dispatchers and OTG-state helpers.
- Dependencies/integration:
  - Pulls together debug, DMA, I/O, gadget, host, and register headers.
  - Heavily used across core, glue, DMA, and debug files.
- Risks:
  - `struct musb` is large and cross-cutting; many subsystems mutate shared fields under spinlock assumptions.
  - Quirk-bit contract is expansive and loosely typed.
- Study notes:
  - Good file for architecture reading: it shows all major state, queues, PM fields, and extension hooks in one place.

## `sources/bpf-next/drivers/usb/musb/musb_cppi41.c`
- Purpose: CPPI41 DMA backend using Linux DMAEngine, including AM335x/DA8xx mode/autoreq programming, transfer completion handling, TX early-interrupt workaround, and channel allocation.
- Important symbols:
  - `struct cppi41_dma_controller`.
  - Transfer flow: `cppi41_configure_channel()`, `cppi41_dma_channel_program()`, `cppi41_dma_callback()`, `cppi41_trans_done()`.
  - Hardware mode setup: `cppi41_set_dma_mode()`, `da8xx_set_dma_mode()`, `cppi41_set_autoreq_mode()`.
  - Channel lifecycle: allocate/release/abort/create/destroy.
- Dependencies/integration:
  - Consumes DMA channels from DT `dma-names`.
  - Calls back into `musb_dma_completion()` when a transfer or sub-transfer finishes.
  - Uses platform quirk bits to switch DA8xx register layout and channel count.
- Risks:
  - Heavy use of silicon-specific workarounds: AM335x toggle corruption, early TX completion, DA8xx teardown delay.
  - RX compatibility explicitly disabled for certain device-side paths due to advisory limitations.
  - Controller returns `NULL` instead of `ERR_PTR` in some failures except `-EPROBE_DEFER`, so callers must tolerate mixed conventions.
- Study notes:
  - Uses packet-sized chunking for workarounds, not whole-transfer DMA in all cases.
  - TX ZLP may be finished in PIO after DMA completes.

## `sources/bpf-next/drivers/usb/musb/musb_debug.h`
- Purpose: Debug-print macros and debugfs API declarations.
- Important symbols:
  - `WARNING`, `INFO`, `ERR`, `musb_dbg()`.
  - `musb_init_debugfs()`, `musb_exit_debugfs()` with `CONFIG_DEBUG_FS` stubs.
- Dependencies/integration:
  - Included by core/debug/trace-related code.
- Risks:
  - `yprintk` uses raw `printk` with function/line prefixes; noisy if overused.
- Study notes:
  - Small header; functionality mainly implemented elsewhere.

## `sources/bpf-next/drivers/usb/musb/musb_debugfs.c`
- Purpose: Debugfs interface for register dumps, test mode control, and host soft-connect/session toggling.
- Important symbols:
  - Register map `musb_regmap`.
  - Files: `regdump`, `testmode`, `softconnect`.
  - `musb_test_mode_write()` supports forcing USB electrical test modes and `test packet`.
- Dependencies/integration:
  - Uses runtime PM around register access.
  - Calls core helpers like `musb_load_testpacket()` and `musb_root_disconnect()`.
- Risks:
  - Debugfs writes can directly alter bus state and session bits.
  - `softconnect` logic only meaningfully handles specific OTG states.
- Study notes:
  - Valuable for bring-up and certification-style testing, especially test packet and raw register dump visibility.

## `sources/bpf-next/drivers/usb/musb/musb_dma.h`
- Purpose: Generic DMA abstraction layer for MUSB core and backend implementations.
- Important symbols:
  - `enum dma_channel_status`.
  - `struct dma_channel`, `struct dma_controller`.
  - Capability macros keyed off Kconfig and platform quirks: `musb_dma_cppi41`, `musb_dma_inventra`, `is_cppi_enabled`, etc.
  - Backend factory prototypes.
- Dependencies/integration:
  - Core uses this abstraction to avoid backend-specific logic in normal transfer paths.
  - Backends must implement channel alloc/program/abort and optional compatibility filtering.
- Risks:
  - API is intentionally thin; backend-specific semantics like short-packet handling are not encoded strongly.
  - Mixed compile-time/runtime capability checks require discipline.
- Study notes:
  - Read alongside `musb_core.c` and backend source to understand how endpoint transfers switch between PIO and DMA.

## `sources/bpf-next/drivers/usb/musb/musb_dsps.c`
- Purpose: TI DSPS wrapper glue around MUSB core, with wrapper-register IRQ handling, OTG polling, optional VBUS IRQ, babble workaround support, optional CPPI41 IRQ ack integration, debugfs regdump, and child-device creation from DT.
- Important symbols:
  - Wrapper description `struct dsps_musb_wrapper`.
  - Glue state `struct dsps_glue`.
  - Polling/status path: `dsps_check_status()`, `otg_timer()`, `dsps_mod_timer*()`.
  - IRQ path: `dsps_interrupt()`.
  - Babble handling: `dsps_sw_babble_control()`, `dsps_musb_recover()`.
  - Probe helper: `dsps_create_musb_pdev()`.
- Dependencies/integration:
  - Another child `musb-hdrc` creator, filling `musb_hdrc_platform_data` from DT properties like `mentor,num-eps`, `mentor,ram-bits`, `mentor,power`.
  - Optional VBUS IRQ only for peripheral mode.
  - Optional CPPI41 wrapper IRQ completion ack through `dsps_dma_controller_callback()`.
- Risks:
  - OTG state, PM runtime, timer polling, and wrapper IRQ semantics are tightly coupled.
  - `usbss_base` is ioremapped from parent OF node index 0; correctness depends on DT layout.
  - Wrapper-specific register bitfields are encoded in data tables; wrong match data would be catastrophic.
- Study notes:
  - This file shows the most elaborate wrapper model: generic DT-driven MUSB child creation plus wrapper-side PM/debug/quirk management.
