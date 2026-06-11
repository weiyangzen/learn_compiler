## `sources/bpf-next/drivers/usb/dwc3/core.c`
- Purpose: main DWC3 core driver implementation for probe/init/teardown, dual-role mode transitions, PHY/clock/reset sequencing, event buffer management, runtime/system PM, and controller revision-specific workarounds.
- Important symbols/config: `dwc3_core_probe`, `dwc3_core_init`, `dwc3_core_exit`, `dwc3_core_remove`, `dwc3_get_dr_mode`, `dwc3_set_prtcap`, `__dwc3_set_mode`, `dwc3_event_buffers_*`, `dwc3_core_soft_reset`, `dwc3_get_properties`; many DT/firmware properties feed quirk bits and thresholds such as `snps,*`, `usb-role-switch`, `usb-psy-name`, `num-hc-interrupters`, `tx-fifo-resize`.
- Dependencies: Linux PM/runtime PM, clock/reset/PHY frameworks, USB PHY and generic PHY APIs, extcon/role-switch, power-supply, xHCI extended capability parsing, plus sibling modules via `dwc3_host_*`, `dwc3_gadget_*`, `dwc3_drd_*`, `dwc3_otg_*`, `dwc3_ulpi_*`, `dwc3_debugfs_*`.
- Integration role: central state machine tying platform/glue drivers to the shared `struct dwc3`; platform drivers mostly prepare resources and call `dwc3_core_probe`, while host/gadget/DRD submodules are entered here based on `dr_mode`, hardware mode, and external role notifications.
- Risks: role switching is concurrency-sensitive (`spin_lock`, `mutex`, workqueue, PM refs); behavior is heavily revision-gated with many silicon-specific branches, so wrong `revision/ip` detection or property configuration can silently misprogram registers; some paths assume PHY arrays exist for port 0; suspend/resume differs by current role and may fail if child drivers or PHY PM ordering diverge.
- Study notes: follow the lifecycle `dwc3_core_probe -> dwc3_core_init -> dwc3_core_init_mode`; then compare unwind paths and PM resume paths, because much of the complexity is symmetric cleanup/re-init rather than steady-state transfer logic.

## `sources/bpf-next/drivers/usb/dwc3/core.h`
- Purpose: primary hardware/software contract for the driver: register map, bitfields, controller revision IDs, event/TRB formats, controller/endpoint/request structs, helper macros, and public prototypes.
- Important symbols/config: `struct dwc3`, `struct dwc3_ep`, `struct dwc3_request`, `struct dwc3_event_buffer`, `struct dwc3_hwparams`, `union dwc3_event`; revision helpers `DWC3_VER_IS*`; mode constants like `DWC3_GCTL_PRTCAP_*`; event/TRB constants; compile-time stubs for host/gadget/DRD/ULPI depending on Kconfig.
- Dependencies: Linux USB gadget/core headers, role/OTG APIs, ULPI, PHY, power-supply, debugfs, DMA, workqueue, locking primitives.
- Integration role: shared ABI within the driver family; all `.c` files depend on these register definitions and `struct dwc3` fields, so this header effectively defines the cross-file state layout and hardware programming vocabulary.
- Risks: `struct dwc3` is very large and mixes runtime state, quirk flags, PM state, and hardware capability caches, which increases coupling; many bitfield macros are revision-specific and easy to misuse outside their valid IP/version range; some naming reflects historical behavior and quirks rather than clean abstraction.
- Study notes: start with `struct dwc3`, then the revision macros, then event/TRB structs; those three areas explain most control flow in the implementation files.

## `sources/bpf-next/drivers/usb/dwc3/debug.h`
- Purpose: debug/trace helper header translating numeric modes, commands, link states, TRB types, and event words into readable strings.
- Important symbols/config: `dwc3_mode_string`, `dwc3_gadget_ep_cmd_string`, `dwc3_gadget_generic_cmd_string`, `dwc3_gadget_link_string`, `dwc3_ep_event_string`, `dwc3_decode_event`, plus `CONFIG_DEBUG_FS`-guarded debugfs prototypes/stubs.
- Dependencies: `core.h` types and constants, standard kernel formatting helpers like `snprintf/scnprintf`, USB test/event constants.
- Integration role: used by debugfs and likely trace/debug paths to avoid embedding decoding logic in operational code; keeps debugging representations close to hardware constants.
- Risks: string tables must track register/event definitions manually; unknown/default fallbacks avoid crashes but can hide new event types until explicitly added.
- Study notes: useful companion while reading event handling code elsewhere, especially endpoint event status decoding and EP0 phase formatting.

## `sources/bpf-next/drivers/usb/dwc3/debugfs.c`
- Purpose: exposes debugfs interfaces for reg dumps, mode switching, test mode, link state, LSP debug mux output, and per-endpoint FIFO/TRB/debug info.
- Important symbols/config: `dwc3_regs[]` static register inventory, `dwc3_debugfs_init/exit`, `dwc3_debugfs_create_endpoint_dir`, files `regdump`, `lsp_dump`, `mode`, `testmode`, `link_state`, and per-endpoint files like `trb_ring`, `tx_fifo_size`, `GDBGEPINFO`.
- Dependencies: debugfs/seq_file APIs, PM runtime, `dwc3_core_fifo_space`, gadget helpers such as `dwc3_gadget_set_test_mode` and `dwc3_gadget_set_link_state`, plus lock-protected MMIO reads.
- Integration role: strictly observability/control surface layered on top of core state; it can also trigger role switches in OTG mode via `dwc3_set_mode`, making it an active debug interface rather than read-only diagnostics.
- Risks: debugfs writes allow runtime mode/test-state manipulation, so misuse can destabilize the controller; large static register table assumes register space layout from `core.h`; many reads require the device to be runtime-resumed and lock-held, so PM/locking bugs show up here quickly.
- Study notes: the per-endpoint views are a good map of what the driver considers important runtime internals: FIFO occupancy, request queues, TRB ring contents, and endpoint debug registers.

## `sources/bpf-next/drivers/usb/dwc3/drd.c`
- Purpose: dual-role and OTG orchestration layer handling extcon notifications, USB role switch integration, OTG IRQ processing, and host/device sub-mode transitions within OTG mode.
- Important symbols/config: `dwc3_drd_init/exit`, `dwc3_otg_init/exit/update`, `dwc3_drd_notifier`, `dwc3_usb_role_switch_set/get`, OTG event masks like `DWC3_OTG_ALL_EVENTS`, and OTG register setup helpers.
- Dependencies: extcon, platform IRQ APIs, role-switch framework, OTG register definitions from `core.h`, and core/host/gadget entry points.
- Integration role: bridges external cable/role signals to the core’s `desired_dr_role` and OTG-role state; when no extcon is present it falls back to the hardware OTG block and its interrupts.
- Risks: state is split between `current_dr_role` and `current_otg_role`; cleanup and re-entry paths mix spinlocked register updates with host/gadget subsystem calls; notifier and IRQ-driven mode changes can race with debugfs-driven mode writes or PM transitions.
- Study notes: separate “DRD” from “OTG”: DRD is the policy/plumbing entry, while OTG helpers directly program `OCFG/OCTL/OEVTEN` and manage A-device/B-device flows.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-am62.c`
- Purpose: TI AM62 glue driver configuring wrapper registers, PHY PLL reference clock programming through syscon, optional VBUS divider, TI erratum workaround, child core population, and wrapper-level PM.
- Important symbols/config: `struct dwc3_am62`, `dwc3_ti_init`, `phy_syscon_pll_refclk`, rate table `dwc3_ti_rate_table`, wrapper registers like `USBSS_MODE_CONTROL`, `USBSS_WAKEUP_CONFIG`, `USBSS_DEBUG_CFG`; DT properties `ti,syscon-phy-pll-refclk`, `ti,vbus-divider`.
- Dependencies: syscon/regmap, clocks, OF child population, PM runtime, wrapper MMIO, optional second resource for PHY erratum fix.
- Integration role: prepares TI-specific hardware environment before spawning the generic DWC3 core as a child platform device via `of_platform_populate`; PM keeps the wrapper and refclk coherent across suspend/resume.
- Risks: clock-rate matching is table-driven and rejects unsupported refclk values; resume path infers power/context loss by reading `USBSS_DEBUG_CFG`; wakeup configuration depends on current operational mode bits in wrapper status rather than direct core state.
- Study notes: this file is mostly pre-core hardware enablement; compare its PM with core PM to see how wrapper-level context loss is handled separately from DWC3 internal reinit.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-apple.c`
- Purpose: Apple Silicon glue driver implementing a nonstandard bring-up/teardown sequence tied to cable events and USB role switching, with deferred first core probe and Apple-specific register programming.
- Important symbols/config: `enum dwc3_apple_state`, `dwc3_apple_init/exit`, `dwc3_apple_core_probe`, `dwc3_apple_setup_cio`, `dwc3_usb_role_switch_set/get`; vendor MMIO at `APPLE_DWC3_*` offsets and role-switch-only operation.
- Dependencies: reset control, role-switch framework, generic DWC3 core APIs, PHY mode programming, Apple-specific MMIO region named `"dwc3-apple"`, and a separate core resource named `"dwc3-core"`.
- Integration role: replaces ordinary boot-time `dwc3_core_probe` usage with a cable-driven lifecycle: keep core off until role is known, then fully tear down and reinitialize on every connect/disconnect or role change.
- Risks: highly platform-specific ordering assumptions; `dwc3_core_probe` is intentionally deferred and `skip_core_init_mode` is used, so integration depends on this glue owning mode transitions completely; repeated full teardown/reinit on every cable event is expensive but encoded as required correctness behavior.
- Study notes: the long file comment is essential design context; the state machine is small but every transition is doing real hardware sequencing, not just bookkeeping.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-exynos.c`
- Purpose: Samsung Exynos glue driver that powers clocks/regulators, selects SoC-specific clock name sets from match data, and populates the DWC3 child from DT.
- Important symbols/config: `struct dwc3_exynos_driverdata`, SoC tables like `exynos5433_drvdata`, `dwc3_exynos_probe/remove`, PM callbacks that gate clocks and regulators.
- Dependencies: clock and regulator frameworks, OF match data, OF child population.
- Integration role: thin resource wrapper around the generic core; all controller logic remains in the child DWC3 device.
- Risks: suspend-clock handling is slightly irregular because `suspend_clk_idx` can be enabled separately from the general enable loop, so cleanup symmetry deserves scrutiny; no special runtime PM integration here, only system sleep.
- Study notes: this is a good example of a minimal glue layer whose main job is mapping board-specific power/clock topology into a child DWC3 instance.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-generic-plat.c`
- Purpose: generic platform glue consolidating reset/clock enablement and allowing per-compatible lightweight init hooks and software properties before calling `dwc3_core_probe`.
- Important symbols/config: `struct dwc3_generic`, `struct dwc3_generic_config`, `dwc3_generic_probe/remove`, per-platform hooks `dwc3_eic7700_init`, `dwc3_spacemit_k1_init`; match table carries optional `init` and `struct dwc3_properties`.
- Dependencies: reset control arrays, bulk clocks, syscon/regmap for EIC7700, optional regulator enable for Spacemit host VBUS, generic core PM helpers for suspend/runtime PM.
- Integration role: intended as a reusable wrapper for platforms that only need reset/clock plumbing plus tiny pre-core register/property tweaks, avoiding bespoke glue drivers.
- Risks: compatibility behavior is partly data-driven and partly hook-driven, so subtle platform differences can accumulate here; PM only gates clocks around core PM and assumes resets remain appropriate across suspend/resume.
- Study notes: the `dwc3_properties` handoff is important because it shows how glue drivers can inject non-DT software properties into the common core without editing `core.c`.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-google.c`
- Purpose: Google-specific glue driver integrating power domains, bulk resets/clocks, PME wake IRQs, host hibernation/power-gating coordination, and optional USB2-only configuration.
- Important symbols/config: `struct dwc3_google`, reset init `dwc3_google_rst_init`, PMU state helper `dwc3_google_set_pmu_state`, PME IRQ flow `dwc3_google_clear_pme_irqs`/`dwc3_google_resume_irq`, power-domain init/deinit, `is_hibernation`, `is_usb2only`.
- Dependencies: syscon/regmap, PM domains and device links, bulk clocks/resets, threaded IRQs, DWC3 core PM entry points.
- Integration role: adds a platform-specific suspend model where host-mode runtime/system suspend may become hibernation instead of full teardown; also coordinates separate “psw” and “top” power domains around the core.
- Risks: suspend/resume logic is split between generic DWC3 PM and Google wrapper PM, with special host hibernation behavior; PME IRQ clearing uses required write-1/write-0 semantics and must stay consistent with hardware; top-domain wakeup handling is easy to break if device-link or notifier ordering changes.
- Study notes: focus on `dwc3_google_suspend/resume` after understanding `dwc3_suspend_common`; this file is essentially a policy layer deciding when the core should be power-gated versus left in a wake-capable hibernation state.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-haps.c`
- Purpose: PCI glue for Synopsys HAPS platforms that instantiates the DWC3 platform device from PCI resources and attaches a software node with core properties.
- Important symbols/config: `struct dwc3_haps`, `dwc3_haps_probe/remove`, `initial_properties`/`dwc3_haps_swnode`, PCI ID table with one entry constrained by USB class to avoid false matches.
- Dependencies: PCI core, platform device APIs, software node/property framework.
- Integration role: converts a PCI-discovered block into the standard platform-style DWC3 core instance expected by the rest of the driver stack.
- Risks: resource translation is simple but relies on PCI BAR0 and IRQ naming conventions; software-node properties are static and may not cover future platform quirks; incorrect class matching would bind this to non-USB Synopsys devices, hence the explicit class workaround.
- Study notes: this is a clean example of using software properties to steer `core.c` without DT/ACPI firmware bindings.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-imx.c`
- Purpose: NXP i.MX glue driver handling blkctl/glue MMIO programming, wakeup IRQs, autosuspend policy hooks, clock management, software properties, and PM coordination with full-reinit semantics.
- Important symbols/config: `struct dwc3_imx`, glue register programming in `dwc3_imx_configure_glue`, wakeup control via `USB_WAKEUP_CTRL`, PM helpers `dwc3_imx_suspend/resume`, glue callback `dwc3_imx_pre_set_role`, software node with `xhci-missing-cas-quirk` and `xhci-skip-phy-init-quirk`.
- Dependencies: clocks, IRQs, runtime PM, platform MMIO resources named `blkctl`, optional `glue`, and `core`, plus generic DWC3 PM/core APIs.
- Integration role: wraps the common core with i.MX-specific port-power polarity/permanent-attach configuration and an out-of-band wakeup interrupt path that interacts with runtime suspend differently for host and device roles.
- Risks: wakeup flow depends on wrapper registers plus an extra IRQ state machine (`pm_suspended`, `wakeup_pending`); the driver injects `needs_full_reinit = true`, so resume behavior assumes core context may be lost; host autosuspend is intentionally disabled via glue callback to avoid a connection-detection gap.
- Study notes: this file shows a more invasive glue integration than Exynos/generic-plat because it actively influences core PM policy through `glue_ops` and software properties, not just clocks/resets.
