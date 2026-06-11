## `sources/bpf-next/drivers/usb/phy/phy-tegra-usb.c`
- Purpose: Tegra USB PHY driver covering UTMI, ULPI, and HSIC variants, with SoC-specific behavior split between Tegra20 and Tegra30+ via `tegra_phy_soc_config`.
- Important symbols/config: large register/bitfield map; `tegra_freq_table` derives PLL timing from `pll_u` parent rate; core paths are `utmi_phy_power_on/off()`, `ulpi_phy_power_on/off()`, `uhsic_phy_power_on/off()`, `tegra_usb_phy_init()/shutdown()`, and DT parsing in `utmi_phy_probe()`.
- Dependencies/integration: plugs into the legacy USB PHY framework through `usb_add_phy_dev()`, uses clocks/resets/regulators/GPIOs/regmap/OF, optionally binds PMC sleepwalk regmap via `nvidia,pmc`, and for ULPI creates an OTG ULPI PHY using `devm_otg_ulpi_create()` plus `ulpi_viewport_access_ops`.
- Risks/study notes: shared UTMI pad state is global (`utmip_pad_count`, `utmip_pad_lock`) and wake handling mutates the refcount in subtle ways; wake IRQ is dynamically requested/freed and shared with controller logic; ULPI wakeup is explicitly unsupported; many paths are register-order sensitive and depend on DT tuning properties being present and correct.

## `sources/bpf-next/drivers/usb/phy/phy-twl6030-usb.c`
- Purpose: TWL6030 PMIC USB transceiver companion for OMAP/MUSB OTG, handling VBUS/ID detection, SRP, and VBUS drive control.
- Important symbols/config: `struct twl6030_usb` tracks IRQs, regulator, delayed/work items, and `linkstat`; key flows are `twl6030_usb_ldo_init()`, `twl6030_usb_irq()`, `twl6030_usbotg_irq()`, `twl6030_set_vbus()`, and `twl6030_start_srp()`.
- Dependencies/integration: uses TWL I2C register access (`twl_i2c_*`), MUSB mailbox notifications (`musb_mailbox()`), comparator registration (`omap_usb2_set_comparator()`), threaded IRQs, regulator control, and exposes cable state through the read-only `vbus` sysfs attribute.
- Risks/study notes: state updates in IRQ paths are only partially protected despite `lock` existing; probe uses manual `regulator_get()/put()` rather than devm; ID/VBUS behavior is encoded in literal register writes, so datasheet alignment matters; initial state detection is deferred to work rather than done synchronously.

## `sources/bpf-next/drivers/usb/phy/phy-ulpi-viewport.c`
- Purpose: tiny transport layer implementing ULPI register reads/writes through a memory-mapped ULPI viewport register.
- Important symbols/config: `ULPI_VIEW_*` bit definitions, `ulpi_viewport_wait()`, `ulpi_viewport_read()`, `ulpi_viewport_write()`, and exported `ulpi_viewport_access_ops`.
- Dependencies/integration: depends on `usb_phy->io_priv` pointing at the viewport MMIO window and is consumed by ULPI-based PHY drivers such as the Tegra ULPI path.
- Risks/study notes: all transactions depend on short atomic polling timeouts; there is no controller-specific recovery beyond returning the timeout/error.

## `sources/bpf-next/drivers/usb/phy/phy-ulpi.c`
- Purpose: generic ULPI transceiver helper that identifies a ULPI chip, checks scratch-register integrity, programs OTG/interface/function-control flags, and provides OTG host/VBUS hooks.
- Important symbols/config: `struct ulpi_info`, hardcoded `ulpi_ids[]`, `ulpi_set_otg_flags()`, `ulpi_set_fc_flags()`, `ulpi_set_ic_flags()`, `ulpi_init()`, `ulpi_set_host()`, `ulpi_set_vbus()`, and `devm_otg_ulpi_create()`.
- Dependencies/integration: sits above a `usb_phy_io_ops` transport such as viewport access; populates `struct usb_phy` and `struct usb_otg` for legacy OTG users.
- Risks/study notes: `ulpi_set_host()` and `ulpi_set_vbus()` read ULPI registers without checking negative return values before bit-twiddling; supported IDs are informational only, so unknown chips still proceed if integrity/flag programming succeeds.

## `sources/bpf-next/drivers/usb/phy/phy.c`
- Purpose: core legacy USB PHY registry plus charger/extcon integration, notifier fanout, uevent generation, and managed lookup helpers.
- Important symbols/config: global `phy_list` guarded by `phy_lock`; lookup/add/remove APIs (`usb_get_phy*`, `usb_add_phy*`, `usb_remove_phy()`); charger helpers (`usb_phy_set_charger_current()`, `usb_phy_set_charger_state()`, `usb_phy_get_charger_current()`); extcon hookup in `usb_add_extcon()`.
- Dependencies/integration: every legacy PHY driver registers here; consumers get PHYs by type, device node, or phandle; charger state is surfaced via notifier chains and `KOBJ_CHANGE` uevents with `USB_CHARGER_STATE` / `USB_CHARGER_TYPE`.
- Risks/study notes: `usb_add_phy_dev()` allows multiple PHYs without duplicate-type checks, unlike `usb_add_phy()`; charger signaling is asynchronous via workqueues; extcon behavior changes depending on whether driver supplied `vbus_nb` versus relying on charger-type notifiers.

## `sources/bpf-next/drivers/usb/renesas_usbhs/Kconfig`
- Purpose: build gate for the Renesas USBHS controller driver.
- Important symbols/config: `CONFIG_USB_RENESAS_USBHS` is tristate, depends on gadget support and relevant Renesas/SH architectures or `COMPILE_TEST`, and constrains built-in use when `EXTCON=m`.
- Dependencies/integration: this symbol enables compilation of the aggregated `renesas_usbhs` object in the directory Makefile.
- Risks/study notes: the `depends on EXTCON || !EXTCON` line is specifically about link-time built-in/module consistency.

## `sources/bpf-next/drivers/usb/renesas_usbhs/Makefile`
- Purpose: object composition for the Renesas USBHS driver.
- Important symbols/config: base objects are `common.o mod.o pipe.o fifo.o rcar2.o rcar3.o rza.o rza2.o`; host support adds `mod_host.o`; gadget support adds `mod_gadget.o`.
- Dependencies/integration: `CONFIG_USB_RENESAS_USBHS` builds one combined `renesas_usbhs.o`; host/gadget roles are optional subfeatures layered onto the same core.
- Risks/study notes: the driver is intentionally monolithic, so shared state in `common/mod/pipe/fifo` underpins both HCD and UDC sides.

## `sources/bpf-next/drivers/usb/renesas_usbhs/common.c`
- Purpose: shared controller core for Renesas USBHS: low-level register helpers, system/bus control, hotplug orchestration, SoC match/probe/remove, and suspend/resume.
- Important symbols/config: `usbhs_read/write/bset()`, `usbhs_sys_*()`, `usbhs_usbreq_*()`, `usbhs_set_device_config()`, `usbhsc_power_ctrl()`, `usbhsc_hotplug()`, `usbhs_probe()`, runtime-PM/clock/reset handling, and `usbhs_of_match`.
- Dependencies/integration: binds platform callbacks from SoC-specific `*_plat_info`, integrates extcon role hints, initializes `pipe`, `fifo`, and `mod` sublayers, and switches between autonomy and runtime-powered hotplug models.
- Risks/study notes: probe ordering is delicate because registers are touched before final power policy is established; hotplug role selection can reject mismatched extcon cable/ID state; remove explicitly `devm_free_irq()`s a devm-requested IRQ to synchronize teardown before freeing internals.

## `sources/bpf-next/drivers/usb/renesas_usbhs/common.h`
- Purpose: central hardware register map, bit definitions, `usbhs_priv`, and shared helper declarations for the Renesas USBHS stack.
- Important symbols/config: register offsets for SYSCFG/FIFO/PIPE/INTSTS/etc., bitfields like `SCKE`, `DPRPU`, `PID_*`, and core struct `usbhs_priv` containing callbacks, driver params, extcon, reset/clocks, and submodule state.
- Dependencies/integration: included by essentially every source file in the directory; establishes the ABI between common, mod, fifo, pipe, and SoC glue.
- Risks/study notes: this header encodes controller register semantics directly, so cross-file reasoning depends heavily on these definitions staying aligned with hardware docs.

## `sources/bpf-next/drivers/usb/renesas_usbhs/fifo.c`
- Purpose: packet engine for FIFO transfers, handling queueing, PIO paths, DMA paths, DCP control/data/status stages, and BRDY/BEMP interrupt-driven progress.
- Important symbols/config: `usbhs_pkt_*()` queue API, handler vtables in `struct usbhs_pkt_handle`, PIO handlers (`usbhs_fifo_pio_push/pop_handler`), DMA handlers (`usbhs_fifo_dma_push/pop_handler`), FIFO selection/barrier/clear helpers, and DMA init/complete plumbing.
- Dependencies/integration: tightly coupled to `pipe.c` for pipe state and `mod.c` for IRQ callback registration; host and gadget paths both enqueue `usbhs_pkt`s and rely on these handlers to complete URBs/requests.
- Risks/study notes: behavior is highly stateful and lock-heavy; DMA use is gated by transfer size, endpoint type, alignment, and available channels, with fallback to PIO; several paths depend on preserving DATA0/1 and FIFO selection ordering correctly to avoid stuck transfers.

## `sources/bpf-next/drivers/usb/renesas_usbhs/fifo.h`
- Purpose: FIFO-layer types and interfaces for packetized transfers.
- Important symbols/config: `struct usbhs_fifo`, `struct usbhs_fifo_info`, `struct usbhs_pkt`, `struct usbhs_pkt_handle`, exported handler instances, and queue/probe/init APIs.
- Dependencies/integration: shared by host, gadget, and pipe code; provides the common packet abstraction used as the completion unit above raw FIFO access.
- Risks/study notes: `usbhs_pkt` stores DMA result pointers, work structs, and queue linkage, so lifetime is sensitive to completion ordering in `fifo.c`.

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod.c`
- Purpose: role-module switchboard for host/gadget registration plus top-level interrupt dispatch and callback masking.
- Important symbols/config: autonomy helpers (`usbhs_mod_autonomy_mode()`), module registry/current-role selectors (`usbhs_mod_register()`, `usbhs_mod_change()`), `usbhs_mod_probe()`, status helpers, `usbhs_interrupt()`, and `usbhs_irq_callback_update()`.
- Dependencies/integration: mediates between `common.c` and role-specific `mod_host.c` / `mod_gadget.c`; owns the single hardware IRQ and fans it out through function pointers in `struct usbhs_mod`.
- Risks/study notes: interrupt clear sequencing is explicitly “picky” and uses magic masks (`INTSTS0_MAGIC`, `INTSTS1_MAGIC`); wrong callback enable/disable order can lose or retrigger interrupts.

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod.h`
- Purpose: role-module interface contract for Renesas USBHS.
- Important symbols/config: `struct usbhs_irq_state`, `struct usbhs_mod`, `struct usbhs_mod_info`, helper macros `usbhs_mod_call()` / `usbhs_mod_info_call()`, and conditional declarations for host/gadget probe/remove depending on Kconfig.
- Dependencies/integration: lets `common.c` and `mod.c` call into whichever role is active without hardcoding host/gadget internals.
- Risks/study notes: callback fields are sparse and optional by design, so many code paths treat missing functions as normal rather than exceptional.

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod_gadget.c`
- Purpose: USB gadget/UDC implementation for Renesas USBHS.
- Important symbols/config: `struct usbhsg_gpriv`, endpoint wrapper `struct usbhsg_uep`, request wrapper `struct usbhsg_request`, endpoint ops (`usbhsg_ep_ops`), gadget ops (`usbhsg_gadget_ops`), control-request handlers for standard requests, and start/stop glue (`usbhsg_try_start/stop()`).
- Dependencies/integration: builds on `pipe` and `fifo` layers for actual data movement, registers a UDC with `usb_add_gadget_udc()`, optionally binds a legacy transceiver via `devm_usb_get_phy()`, and uses the common hotplug path via `vbus_session`.
- Risks/study notes: wedge state is stored at gadget scope, not per-endpoint; queue giveback crosses the shared USBHS spinlock boundary deliberately; control handling mixes internal standard-request emulation with delegation to gadget driver `setup()`.

## `sources/bpf-next/drivers/usb/renesas_usbhs/mod_host.c`
- Purpose: USB HCD implementation for the same controller, including root-hub emulation, URB scheduling, pipe reuse across devices/endpoints, and host-mode attach/detach interrupts.
- Important symbols/config: `struct usbhsh_hpriv`, `usbhsh_device` / `usbhsh_ep` mapping layer, `usbhsh_urb_enqueue()/dequeue()`, DCP setup/data/status stage helpers, root hub ops (`usbhsh_hub_status_data()`, `usbhsh_hub_control()`), and `hc_driver usbhsh_driver`.
- Dependencies/integration: uses common/fifo/pipe layers plus USB core HCD APIs; host mode is selected and started by `common.c` hotplug logic through `mod.c`.
- Risks/study notes: hardware limits are central here: few address slots, few pipes, and no isochronous support in enqueue; control transfers synchronously wait for setup completion; pipe reuse requires careful toggle preservation (`usbhsh_endpoint_sequence_save()`).

## `sources/bpf-next/drivers/usb/renesas_usbhs/pipe.c`
- Purpose: controller pipe allocator/configurator, including register programming, PID/STALL control, buffer setup, data toggle handling, and DCP helpers.
- Important symbols/config: `usbhs_pipe_malloc/free()`, `usbhs_pipe_config_update()`, `usbhs_pipe_enable/disable/stall()`, `usbhs_pipe_set_trans_count_if_bulk()`, `usbhs_pipe_clear_without_sequence()`, DCP helpers, and pipe probe/remove/init.
- Dependencies/integration: shared foundation for both host and gadget data paths; `fifo.c` depends on FIFO/pipe association and running/accessibility helpers.
- Risks/study notes: register access is order-sensitive and often requires `PIPESEL` selection plus busy polling; random PIPEnTRN/TRE register layout is hardcoded via switch statements; toggle/BFRE preservation is subtle and easy to break.

## `sources/bpf-next/drivers/usb/renesas_usbhs/pipe.h`
- Purpose: pipe-layer structs, flags, iteration macros, and public API.
- Important symbols/config: `struct usbhs_pipe`, `struct usbhs_pipe_info`, flag bits for used/direction/running state, iteration helpers over configured pipes, and pipe/DCP function declarations.
- Dependencies/integration: consumed by FIFO, host, gadget, and common layers; acts as the state carrier linking transfer logic to hardware pipe instances.
- Risks/study notes: `usbhs_pipe_number()` and DCP-as-index-0 are structural assumptions used throughout the driver.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.c`
- Purpose: R-Car Gen2 platform glue for generic PHY acquisition and PHY-powered controller on/off sequencing.
- Important symbols/config: `usbhs_rcar2_hardware_init()`, `usbhs_rcar2_hardware_exit()`, `usbhs_rcar2_power_ctrl()`, and exported `usbhs_rcar_gen2_plat_info`.
- Dependencies/integration: selected from OF match data in `common.c`; uses the generic PHY framework to populate `priv->phy` and power the controller.
- Risks/study notes: behavior depends on `CONFIG_GENERIC_PHY`; without it, init returns `-ENXIO`, so this platform glue is not a no-op fallback.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar2.h`
- Purpose: declaration header for the R-Car Gen2 platform-info object.
- Important symbols/config: `extern const struct renesas_usbhs_platform_info usbhs_rcar_gen2_plat_info;`
- Dependencies/integration: included by `common.c` for OF match table wiring.
- Risks/study notes: no logic; value is in showing that SoC specialization is data-driven via platform-info tables.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.c`
- Purpose: R-Car Gen3 platform glue, mainly low-power and PLL-related register sequencing around `LPSTS`, `UGCTRL`, `UGCTRL2`, and `UGSTS`.
- Important symbols/config: 32-bit helpers `usbhs_write32/read32()`, `usbhs_rcar3_power_ctrl()`, `usbhs_rcar3_power_and_pll_ctrl()`, and exported `usbhs_rcar_gen3_plat_info` / `usbhs_rcar_gen3_with_pll_plat_info`.
- Dependencies/integration: chosen by compatible string from `common.c`; enables multi-clock and USB-DMAC driver parameters for Gen3 families.
- Risks/study notes: `usbhs_rcar3_power_and_pll_ctrl()` polls for `UGSTS_LOCK` but never reports timeout failure; `UGCTRL2` requires reserved bits to remain fixed, so helper use is important.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rcar3.h`
- Purpose: declaration header for the two R-Car Gen3 platform-info variants.
- Important symbols/config: externs for `usbhs_rcar_gen3_plat_info` and `usbhs_rcar_gen3_with_pll_plat_info`.
- Dependencies/integration: included by `common.c` for OF match binding.
- Risks/study notes: no behavior, but distinguishes boards needing explicit PLL reset release from those that do not.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rza.c`
- Purpose: RZ/A platform glue that selects the clock source, enables the internal USB PLL, and exits suspend mode for the controller.
- Important symbols/config: `usbhs_rza1_hardware_init()` and exported `usbhs_rza1_plat_info`; key register bits are `UCKSEL`, `UPLLE`, and `SUSPM`.
- Dependencies/integration: invoked through the generic platform-callback path in `common.c`; only provides `hardware_init` and `get_id`, not separate power on/off hooks.
- Risks/study notes: clock discovery uses global DT node-name lookups (`usb_x1`, `extal`) rather than local phandles; missing or unexpected clock-frequency values cause init failure.

## `sources/bpf-next/drivers/usb/renesas_usbhs/rza.h`
- Purpose: declaration header for RZ/A and RZ/G2L platform-info objects.
- Important symbols/config: externs for `usbhs_rza1_plat_info`, `usbhs_rza2_plat_info`, and `usbhs_rzg2l_plat_info`.
- Dependencies/integration: lets `common.c` reference SoC-specific platform data without embedding definitions.
- Risks/study notes: only declarations are visible here; behavior for `rza2` and `rzg2l` lives outside this prompt.
