## `sources/bpf-next/drivers/usb/cdns3/cdnsp-trace.h`
- Purpose: tracepoint definition header for the Cadence CDNSP gadget/device-side driver; it captures endpoint, request, TRB, ring, context, port, and control-request state for runtime debugging.
- Important symbols: `TRACE_SYSTEM cdnsp-dev`, `CDNSP_MSG_MAX`, many `DECLARE_EVENT_CLASS` templates (`cdnsp_log_ep`, `cdnsp_log_trb`, `cdnsp_log_request`, `cdnsp_log_ring`, etc.) and concrete `DEFINE_EVENT` instances. Custom `TRACE_EVENT`s cover TRB lookup, port capability info, and stream calculations.
- Dependencies/integration: depends on structure layouts from `cdnsp-gadget.h` and string/decoder helpers from `cdnsp-debug.h` such as `cdnsp_decode_trb()`, `cdnsp_decode_ep_context()`, `cdnsp_ring_type_string()`, and `usb_decode_ctrl()`. Included by runtime code plus `trace/define_trace.h`.
- Risks/study notes: trace assignments dereference deep nested pointers (`state->new_deq_seg`, `preq->pep`, `ring->enq_seg`) and assume valid objects at trace call sites. `CDNSP_MSG_MAX` is intentionally below trace buffer limits, but verbose decoders can still truncate messages.

## `sources/bpf-next/drivers/usb/cdns3/core.c`
- Purpose: top-level CDNS3/CDNSP DRD orchestration for role initialization, role switching, wakeup IRQ handling, runtime/system power transitions, and core probe/remove helpers.
- Important symbols: `cdns_role_start()`, `cdns_role_stop()`, `cdns_core_init_role()`, `cdns_hw_role_state_machine()`, `cdns_hw_role_switch()`, `cdns_role_set()/get()`, `cdns_wakeup_irq()`, `cdns_init()/remove()`, `cdns_suspend()/resume()`.
- Dependencies/integration: consumes `struct cdns` from `core.h`; delegates OTG/strap/version logic to `drd.c`, host role registration to `cdns_host_init()`, gadget role registration through `cdns->gadget_init`, and integrates Linux USB role-switch plus PM-runtime APIs.
- Risks/study notes: role transitions are split across mutex-protected state mutation and external start/stop callbacks, so sequencing matters. `cdns_remove()` unconditionally unregisters `role_sw`, unlike the guarded failure path in `cdns_init()`, so correctness depends on unregister tolerating null/uninitialized handles.

## `sources/bpf-next/drivers/usb/cdns3/core.h`
- Purpose: shared public header for Cadence DRD core state, role-driver abstraction, platform quirks, controller version constants, and exported lifecycle APIs.
- Important symbols: `struct cdns_role_driver`, `struct cdns3_platform_data`, `struct cdns`; version tags `CDNS3_CONTROLLER_V0/V1` and `CDNSP_CONTROLLER_V2`; PM wrappers for `cdns_suspend()/resume()`.
- Dependencies/integration: anchors the entire `cdns3` subtree; host, gadget, and DRD code all populate `struct cdns.roles[]`, PHY pointers, IRQs, register mappings, and `gadget_init`.
- Risks/study notes: the role array is indexed by `enum usb_role`, so callers must keep `USB_ROLE_NONE/HOST/DEVICE` alignment intact. The comment notes a mutex “used in workqueue”, which matches role-switch serialization and is worth following when studying concurrency.

## `sources/bpf-next/drivers/usb/cdns3/drd.c`
- Purpose: DRD/OTG hardware control for Cadence controllers: version detection, strap interpretation, IRQ setup, host/device bus requests, OTG-mode programming, and power-loss detection.
- Important symbols: `cdns_set_mode()`, `cdns_get_id()/get_vbus()`, `cdns_clear_vbus()/set_vbus()`, `cdns_is_host()/is_device()`, `cdns_drd_host_on/off()`, `cdns_drd_gadget_on/off()`, `cdns_drd_update_mode()`, `cdns_drd_init()/exit()`, `cdns_power_is_lost()`.
- Dependencies/integration: uses register layout and bit definitions from `drd.h`, core state from `core.h`, PM and PHY APIs, and exports helpers used by core role-switch and resume paths.
- Risks/study notes: version detection relies on register layout heuristics and DID checks; if silicon deviates, mode selection fails early. Mode transitions poll readiness bits with short timeouts and then program PHY mode, so bring-up failures tend to surface as timeout errors rather than richer diagnostics.

## `sources/bpf-next/drivers/usb/cdns3/drd.h`
- Purpose: register-schema and bitfield header for Cadence DRD/OTG blocks across legacy CDNS3 v0, CDNS3 v1, and CDNSP v2 hardware.
- Important symbols: `struct cdns3_otg_regs`, `struct cdns3_otg_legacy_regs`, `struct cdnsp_otg_regs`, `struct cdns_otg_common_regs`, `struct cdns_otg_irq_regs`, plus all `OTGCMD_*`, `OTGSTS_*`, `OTGIEN_*`, `OVERRIDE_*`, and strap/version macros.
- Dependencies/integration: consumed by `drd.c` and indirectly by role-management code; hardware-version branching depends on these layout differences.
- Risks/study notes: several status bits invert meaning between CDNS3 and CDNSP (`*_READY`, strap values), so this header is the key normalization layer. Small mistakes here would mis-detect role straps or readiness state.

## `sources/bpf-next/drivers/usb/cdns3/gadget-export.h`
- Purpose: config-gated gadget init export surface for Cadence cores.
- Important symbols: `cdnsp_gadget_init()` behind `CONFIG_USB_CDNSP_GADGET`, `cdns3_gadget_init()` behind `CONFIG_USB_CDNS3_GADGET`, and `-ENXIO` stub fallbacks.
- Dependencies/integration: lets shared core code compile regardless of whether gadget support for CDNS3/CDNSP is built.
- Risks/study notes: the stubs make missing gadget support a runtime error rather than a link error, which simplifies core code paths but pushes misconfiguration detection later.

## `sources/bpf-next/drivers/usb/cdns3/host-export.h`
- Purpose: config-gated host init export surface for Cadence cores.
- Important symbols: `cdns_host_init()` declaration or `-ENXIO` stub, `cdns_host_exit()` stub.
- Dependencies/integration: included by `core.c` and `host.c` to hide host-role build variability.
- Risks/study notes: this header keys off `CONFIG_USB_CDNS_HOST`, while `core.c` selects host behavior using `CONFIG_USB_CDNSP_HOST` and `CONFIG_USB_CDNS3_HOST`; that visible config-name split is worth validating because it could create mismatched compile/runtime expectations.

## `sources/bpf-next/drivers/usb/cdns3/host.c`
- Purpose: Cadence DRD host-role implementation that instantiates a child `xhci-hcd` platform device and applies Cadence/CDNSP-specific xHCI quirks.
- Important symbols: `xhci_cdns3_plat_start()`, `xhci_cdns3_resume_quirk()`, `xhci_plat_cdns3_xhci`, `xhci_plat_cdnsp_xhci`, `__cdns_host_init()`, `cdns_host_exit()`, `cdns_host_resume()`, `cdns_host_init()`.
- Dependencies/integration: depends on `drd.c` to turn host mode on/off, on xHCI platform headers for quirk structures, and on `struct cdns_role_driver` registration from `core.h`.
- Risks/study notes: initialization calls `cdns_drd_host_on()` before child-device allocation and does not roll it back until error unwind, so failure-path ordering matters. Quirk selection is version-sensitive and mutates copied `xhci_plat_priv`, including optional runtime-PM allowance.

## `sources/bpf-next/drivers/usb/chipidea/Kconfig`
- Purpose: build-time configuration surface for the ChipIdea HDRC core and its glue drivers.
- Important symbols: `USB_CHIPIDEA`, role suboptions `USB_CHIPIDEA_UDC` and `USB_CHIPIDEA_HOST`, and glue-driver configs for PCI, MSM, NPCM, i.MX, generic USB2, and Tegra.
- Dependencies/integration: top-level symbol depends on mixed host/gadget/HAS_DMA conditions and selects `EXTCON`, `RESET_CONTROLLER`, `USB_ULPI_BUS`, and `USB_ROLE_SWITCH`.
- Risks/study notes: host and gadget can be enabled independently, so runtime code must tolerate single-role builds. Glue drivers mostly default to `USB_CHIPIDEA`, which broadens build coverage.

## `sources/bpf-next/drivers/usb/chipidea/Makefile`
- Purpose: object composition for the ChipIdea subtree.
- Important symbols: `CFLAGS_trace.o := -I$(src)` for trace header discovery, `ci_hdrc-y := core.o otg.o debug.o ulpi.o`, optional additions for `udc.o`, `trace.o`, `host.o`, `otg_fsm.o`, and glue modules.
- Dependencies/integration: maps Kconfig symbols to final built objects and separate glue-driver modules.
- Risks/study notes: trace compilation needs the include-path override because `define_trace.h` reincludes local headers. The core object list shows the subsystem split: generic core plus optional host/gadget/OTG FSM.

## `sources/bpf-next/drivers/usb/chipidea/bits.h`
- Purpose: centralized register-bit definitions for ChipIdea hardware blocks.
- Important symbols: ID/version masks, `USBCMD_*`, `USBi_*`, `PORTSC_*`, `DEVLC_*`, `OTGSC_*`, `USBMODE_*`, `ENDPTCTRL_*`, PHY interface encodings (`PTS_*`).
- Dependencies/integration: used by almost every ChipIdea source file for register access, test mode, OTG, host suspend, and gadget endpoint control.
- Risks/study notes: `PORTSC_PHCD(d)` and separate `DEVLC_*`/`PORTSC_*` encodings are easy to misuse because LPM-capable and non-LPM variants differ. This file is effectively the ABI contract to the hardware register map.

## `sources/bpf-next/drivers/usb/chipidea/ci.h`
- Purpose: master internal header for the ChipIdea driver family: controller state, endpoint abstraction, role abstraction, register-index mapping, and low-level access helpers.
- Important symbols: `struct ci_hdrc`, `struct ci_hw_ep`, `struct ci_role_driver`, `struct hw_bank`, enums `ci_hw_regs`, `ci_role`, `ci_revision`, inline role helpers, `hw_read()/hw_write()`, `ci_otg_is_fsm_mode()`.
- Dependencies/integration: ties together host, gadget, OTG, ULPI, debugfs, and glue drivers. It also bridges generic platform data from `<linux/usb/chipidea.h>` with controller-specific state.
- Risks/study notes: `ci_role_start()` mutates `ci->role` only after successful start, but `ci_role_stop()` clears it before invoking stop, so stop callbacks must not rely on `ci->role`. The inline register helpers implement masked RMW semantics and an i.MX28-specific write path.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.c`
- Purpose: i.MX/S32 glue driver that prepares clocks, usbmisc coordination, PHY/pinctrl/regulator wiring, optional wake IRQ, runtime PM, and instantiates the generic `ci_hdrc` child.
- Important symbols: SoC-specific `ci_hdrc_imx_platform_flag` tables, `usbmisc_get_init_data()`, clock helpers, `ci_hdrc_imx_notify_event()`, `ci_wakeup_irq_handler()`, `ci_hdrc_imx_probe()/remove()`, PM callbacks.
- Dependencies/integration: depends on external usbmisc services declared in `ci_hdrc_imx.h`, DT match data, clock/reset/regulator/pinctrl frameworks, and `ci_hdrc_add_device()`.
- Risks/study notes: probe has a long resource ladder with multiple optional resources and cleanup branches. Wakeup behavior is split between controller suspend/resume helpers and PM callbacks; this is a good file for studying board-specific power-management policy.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_imx.h`
- Purpose: i.MX usbmisc data schema and function prototypes used by the i.MX glue.
- Important symbols: `struct imx_usbmisc_data` fields for overcurrent polarity, ULPI/HSIC, extcon-driven ID/VBUS, PHY tuning values, and available role.
- Dependencies/integration: shared contract between `ci_hdrc_imx.c` and the external usbmisc implementation.
- Risks/study notes: many fields mirror DT-derived policy rather than live hardware state; the `ext_id`/`ext_vbus` flags show how glue communicates external connector ownership to usbmisc.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_msm.c`
- Purpose: Qualcomm MSM glue driver with vendor-register PHY setup, core/fs/iface clocks, reset-controller exposure, optional PHY muxing, and child `ci_hdrc` creation.
- Important symbols: MSM vendor register offsets/bits, `ci_hdrc_msm_por_reset()`, `ci_hdrc_msm_notify_event()`, `ci_hdrc_msm_mux_phy()`, `ci_hdrc_msm_probe()/remove()`.
- Dependencies/integration: uses `ci.h` low-level helpers during `CI_HDRC_CONTROLLER_RESET_EVENT`, participates in extcon/role-switch session-valid override, and exports a reset-controller with two reset lines.
- Risks/study notes: probe manually toggles clocks and reset ordering before child creation. Notify-event logic powers/initializes the PHY on reset and tears it down on stop, so platform data must advertise `CI_HDRC_OVERRIDE_PHY_CONTROL` consistently.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_npcm.c`
- Purpose: Nuvoton NPCM glue for a device-oriented ChipIdea instance with optional core clock and fixed platform-data flags.
- Important symbols: `struct npcm_udc_data`, `npcm_udc_notify_event()`, `npcm_udc_probe()/remove()`.
- Dependencies/integration: creates a child via `ci_hdrc_add_device()` with `CI_HDRC_REQUIRES_ALIGNED_DMA`, `CI_HDRC_FORCE_VBUS_ACTIVE_ALWAYS`, and UTMI PHY mode.
- Risks/study notes: visible bug risk: `probe()` stores the returned child in local `plat_ci` but never assigns `ci->ci`, while `remove()` calls `ci_hdrc_remove_device(ci->ci)`. As written, removal appears to use an uninitialized child pointer.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_pci.c`
- Purpose: PCI transport wrapper that turns specific PCI functions into a `ci_hdrc` child platform device and registers a generic no-op PHY.
- Important symbols: `struct ci_hdrc_pci`, per-platform `ci_hdrc_platform_data` variants, `ci_hdrc_pci_probe()/remove()`, PCI ID table.
- Dependencies/integration: allocates BAR0/IRQ resources for `ci_hdrc_add_device()` and uses `usb_phy_generic_register()` to satisfy PHY expectations.
- Risks/study notes: the comment explicitly warns about `ehci-pci` grabbing the device first. `nres` is fixed at 2 despite a `res[3]` array, so only MEM+IRQ are currently passed through.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_tegra.c`
- Purpose: Tegra glue driver handling reset sequencing, Tegra PHY ownership, runtime PM clock gating, optional double-reset host quirk, and child `ci_hdrc` setup.
- Important symbols: `struct tegra_usb`, SoC info tables, `tegra_usb_reset_controller()`, `tegra_usb_notify_event()`, `tegra_usb_internal_port_reset()`, `tegra_ehci_hub_control()`, `tegra_usb_enter_lpm()`, `tegra_usb_probe()/remove()`.
- Dependencies/integration: hooks custom `enter_lpm`, `hub_control`, and notify-event callbacks into generic ChipIdea core; depends on Tegra-specific reset/OPP/PHY frameworks and EHCI internals.
- Risks/study notes: comments make clear that touching some controller registers before PHY/clock enable can hang the CPU. The custom hub-control path is only active for the “needs-double-reset” quirk, so role/port behavior is platform-specific.

## `sources/bpf-next/drivers/usb/chipidea/ci_hdrc_usb2.c`
- Purpose: generic OF glue for simple ChipIdea USB2 platform devices.
- Important symbols: `struct ci_hdrc_usb2_priv`, default/Zynq/Zevio `ci_hdrc_platform_data`, OF match table, `ci_hdrc_usb2_probe()/remove()`.
- Dependencies/integration: enables an optional clock, copies match-specific platform data, sets `name`, and instantiates the generic `ci_hdrc` child.
- Risks/study notes: this is the minimal glue path, useful as a reference for how little the generic core requires. Platform data is copied and overridden in-place, so later consumers see a concrete per-device structure.

## `sources/bpf-next/drivers/usb/chipidea/core.c`
- Purpose: main ChipIdea HDRC core driver: register-map setup, PHY init, host/gadget/OTG role discovery and startup, IRQ dispatch, extcon/role-switch integration, power management, sysfs/debug hooks, and child-device factory helpers.
- Important symbols: register offset tables `ci_regs_nolpm/lpm`, `hw_device_init()`, `hw_phymode_configure()`, `ci_usb_phy_init()/exit()`, `ci_platform_configure()`, `hw_device_reset()`, `ci_irq_handler()`, `ci_get_platdata()`, `ci_hdrc_add_device()/remove_device()`, `ci_hdrc_probe()/remove()`, PM callbacks.
- Dependencies/integration: central coordinator for `bits.h`, `ci.h`, `host.h`, `udc.h`, `otg.h`, `otg_fsm.h`, extcon, role switch, PHY, regulator, pinctrl, and runtime PM.
- Risks/study notes: the static global `ci_role_switch` descriptor is mutated in `ci_get_platdata()` by setting `fwnode`, which is notable in multi-device scenarios because the descriptor object is shared. Power-loss recovery is explicitly handled by checking `ENDPTLISTADDR` and queuing `power_lost_work`, so resume behavior is more than simple state restore.

## `sources/bpf-next/drivers/usb/chipidea/debug.c`
- Purpose: debugfs inspection/control surface for ChipIdea devices.
- Important symbols: show/write handlers for `device`, `port_test`, `qheads`, `requests`, `otg`, and `registers`; exported helpers `dbg_create_files()` and `dbg_remove_files()`.
- Dependencies/integration: depends on internal controller/queue-head/request layouts from `ci.h` and gadget structures from `udc.h`; wired from core probe/remove.
- Risks/study notes: `qheads` and `requests` dump raw DMA-oriented state and assume gadget mode. Register dumping refuses access while `ci->in_lpm` to avoid touching gated registers.

## `sources/bpf-next/drivers/usb/chipidea/host.c`
- Purpose: ChipIdea host-role implementation using an EHCI HCD with controller-specific overrides, VBUS/regulator handling, suspend quirks, and DMA-alignment workarounds.
- Important symbols: `ehci_ci_portpower()`, `ehci_ci_reset()`, `ehci_ci_overrides`, `host_start()/stop()`, `ci_ehci_hub_control()`, `ci_ehci_bus_suspend()`, aligned-buffer helpers, `ci_hdrc_host_init()`, `ci_hdrc_host_driver_init()`.
- Dependencies/integration: plugs into EHCI core via `ehci_init_driver()`, uses ChipIdea register helpers and platform flags, and registers the host role in `ci->roles`.
- Risks/study notes: the aligned-DMA path wraps URBs lacking 4-byte alignment and copies buffers on map/unmap, which is important for platforms using `CI_HDRC_REQUIRES_ALIGNED_DMA`. Host suspend logic contains controller-specific timing workarounds for resume/SOF behavior and HSIC wake settings.

## `sources/bpf-next/drivers/usb/chipidea/host.h`
- Purpose: config-gated declarations for ChipIdea host-role support.
- Important symbols: `ci_hdrc_host_init()`, `ci_hdrc_host_destroy()`, `ci_hdrc_host_driver_init()` plus no-op/`-ENXIO` stubs.
- Dependencies/integration: lets `core.c` compile against host helpers regardless of `CONFIG_USB_CHIPIDEA_HOST`.
- Risks/study notes: the split between init/destroy/driver-init mirrors the subsystem structure: EHCI driver overrides are registered at module init, while per-controller role registration is per-device.

## `sources/bpf-next/drivers/usb/chipidea/otg.c`
- Purpose: non-FSM OTG/event handling layer for ChipIdea: abstract OTGSC reads/writes, extcon/role-switch signal overriding, ID/VBUS-based role switching, and OTG worker management.
- Important symbols: `hw_read_otgsc()`, `hw_write_otgsc()`, `ci_otg_role()`, `ci_handle_vbus_change()`, `hw_wait_vbus_lower_bsv()`, `ci_handle_id_switch()`, `ci_otg_work()`, `ci_hdrc_otg_init()/destroy()`.
- Dependencies/integration: sits between hardware OTGSC bits and higher-level role logic in `core.c`; cooperates with extcon and USB role-switch by virtualizing ID/VBUS status.
- Risks/study notes: OTGSC access is intentionally overloaded when extcon or role-switch is present, so register reads may no longer reflect hardware pins directly. Role switching serializes through `ci->mutex` and may wait up to 5s for VBUS to fall before entering gadget mode.

## `sources/bpf-next/drivers/usb/chipidea/otg.h`
- Purpose: OTG helper declarations plus a small workqueue enqueue helper.
- Important symbols: `hw_read_otgsc()`, `hw_write_otgsc()`, `ci_hdrc_otg_init()/destroy()`, `ci_otg_role()`, `ci_handle_vbus_change()`, `ci_handle_id_switch()`, `ci_otg_queue_work()`.
- Dependencies/integration: included by core, debug, and OTG FSM code.
- Risks/study notes: `ci_otg_queue_work()` disables IRQ before queueing and re-enables only if `queue_work()` returns false, so the workqueue/IRQ pairing is central to event serialization.

## `sources/bpf-next/drivers/usb/chipidea/otg_fsm.c`
- Purpose: full OTG 2.0 finite-state-machine support for HNP/SRP, timer management, sysfs inputs, OTG IRQ interpretation, and role transitions between host and gadget.
- Important symbols: sysfs attrs `a_bus_req`, `a_bus_drop`, `b_bus_req`, `a_clr_err`; timer arrays/handlers; `ci_otg_add_timer()/del_timer()`, `ci_otg_hrtimer_func()`, `ci_otg_ops`, `ci_otg_fsm_work()`, `ci_otg_fsm_irq()`, `ci_hdrc_otg_fsm_init()/start()/remove()`.
- Dependencies/integration: builds on Linux `otg-fsm` core, ChipIdea OTGSC helpers, generic role start/stop paths, regulator/PHY/VBUS controls, and the OTG workqueue from `otg.c`.
- Risks/study notes: timer scheduling is subtle; `ci_otg_del_timer()` appears to choose the next timer using `ktime_before(next, cur)` rather than picking the earliest timeout, which is worth close review. The file also exposes manual FSM inputs via sysfs, which directly influence live role transitions.

## `sources/bpf-next/drivers/usb/chipidea/otg_fsm.h`
- Purpose: OTG FSM timing constants and config-gated prototypes.
- Important symbols: OTG timing macros such as `TA_WAIT_VRISE`, `TA_WAIT_BCON`, `TB_SRP_FAIL`, `TB_SSEND_SRP`, plus enabled/disabled declarations for FSM helpers.
- Dependencies/integration: consumed by `otg_fsm.c` and guarded by `CONFIG_USB_OTG_FSM`.
- Risks/study notes: constants encode OTG-spec timing expectations and therefore drive behavior in the hrtimer-based FSM. Stubs return `-ENXIO`/`IRQ_NONE` when the FSM feature is disabled.

## `sources/bpf-next/drivers/usb/chipidea/trace.c`
- Purpose: tracepoint instantiation unit plus formatted logging bridge.
- Important symbols: `#define CREATE_TRACE_POINTS`, inclusion of `trace.h`, and `ci_log()` which wraps varargs into `struct va_format` and emits `trace_ci_log()`.
- Dependencies/integration: linked only when device-side tracing is built (`trace.o` is enabled with `CONFIG_USB_CHIPIDEA_UDC`).
- Risks/study notes: this file is intentionally tiny; the real tracing schema lives in `trace.h`.

## `sources/bpf-next/drivers/usb/chipidea/trace.h`
- Purpose: tracepoint schema for ChipIdea device-mode logging and TD/TRB lifecycle inspection.
- Important symbols: `TRACE_SYSTEM chipidea`, `ci_log` trace event, `CHIPIDEA_MSG_MAX`, event class `ci_log_trb`, and concrete events `ci_prepare_td`/`ci_complete_td`.
- Dependencies/integration: depends on `ci.h`, `udc.h`, and `linux/usb/chipidea.h`; used by device-mode code and materialized by `trace.c`.
- Risks/study notes: the TRB/TD event prints token-derived total bytes and status directly from DMA descriptors, so it is useful for queue debugging but tied tightly to internal TD layout and endpoint descriptor validity.
