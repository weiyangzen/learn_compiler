## `sources/bpf-next/drivers/usb/core/usb.c`
Purpose: host-side USB core glue and exported helper library, not a device-specific driver. It owns core init/exit (`usb_init`, `usb_exit`), `struct device_type usb_device_type`, device allocation/lifetime, endpoint/interface lookup helpers, DMA buffer helpers, and some PM/sysfs/debugfs integration.

Important symbols/configuration:
- `nousb` module param gates all USB core bring-up; `usb_disabled()` exports that state.
- `usb_autosuspend_delay` exists only under `CONFIG_PM`; used in `usb_alloc_dev()` to seed runtime PM autosuspend.
- Endpoint helpers: `usb_find_common_endpoints[_reverse]()`, `usb_check_bulk_endpoints()`, `usb_check_int_endpoints()`, `usb_find_alt_setting()`, `usb_ifnum_to_if()`, `usb_altnum_to_altsetting()`.
- Lifetime/refcount helpers: `usb_alloc_dev()`, `usb_get_dev()/usb_put_dev()`, `usb_get_intf()/usb_put_intf()`, `usb_release_dev()`.
- DMA helpers: coherent (`usb_alloc_coherent`, `usb_free_coherent`) via HCD buffer API; noncoherent (`usb_alloc_noncoherent`, `usb_free_noncoherent`) via scatter-gather DMA APIs.
- PM callbacks are wired through `usb_device_pm_ops` into `usb_device_type` when `CONFIG_PM` is enabled.

Dependencies/integration:
- Pulls in bus/class/driver plumbing from the driver core and HCD layer (`usb_bus_type`, `bus_to_hcd`, `usb_register_device_driver`, `usb_hub_init`, `usb_devio_init`, `usb_major_init`).
- Creates/removes sysfs files through callbacks declared in `usb.h`; bus notifier dispatches per-device/per-interface sysfs setup.
- Uses OF/ACPI helpers for topology/device-node assignment, especially in `usb_alloc_dev()`.
- Exports many helpers with `EXPORT_SYMBOL_GPL`, making this file a central ABI surface for other USB drivers.

Risks:
- `usb_find_interface()` calls `put_device(dev)` before returning `to_usb_interface(dev)`; that assumes the caller gets a still-valid pointer after dropping the lookup reference, which is subtle and easy to misuse.
- `usb_alloc_dev()` has complex cleanup/error paths around HCD allocation, topology naming, and OF node selection; topology string overflow is explicitly handled.
- Power-state helpers depend on caller locking/attachment guarantees (`usb_ifnum_to_if`, `usb_lock_device_for_reset` comments matter).
- `__usb_get_extra_descriptor()` only returns `-1`; callers do not get richer parse failure detail.

Study notes:
- This file is the best map of usbcore’s public helper API and object lifetime rules.
- The init/unwind chain in `usb_init()` is a good reference for subsystem ordering and failure rollback discipline.
- `usb_endpoint_max_periodic_payload()` and `usb_endpoint_is_hs_isoc_double()` capture speed-dependent endpoint math that higher layers should not duplicate.

## `sources/bpf-next/drivers/usb/core/usb.h`
Purpose: internal header for `drivers/usb/core`, declaring cross-file usbcore entry points, internal types, and lightweight helpers for identifying USB device/interface/endpoint/port objects.

Important symbols/configuration:
- Declares internal sysfs, authorization, configuration, PM, hub, usbfs, ACPI, and notification hooks used across usbcore.
- `usb_get_max_power()` encodes the speed-dependent unit conversion for `bMaxPower`.
- `is_usb_device()`, `is_usb_interface()`, `is_usb_endpoint()`, `is_usb_port()`, `is_root_hub()` are inline type predicates used widely in the core.
- `CONFIG_PM` and `CONFIG_ACPI` control whether real implementations or no-op stubs are visible.

Dependencies/integration:
- Bridges `usb.c` with other core files by exposing `usb_device_type`, `usb_if_device_type`, `usb_generic_driver`, `usb_bus_type`, `usbmisc_class`, usbfs file ops, and PM helpers.
- Makes bus notifications, hub management, device authorization, and BOS/configuration logic callable without circular includes.

Risks:
- This header exposes many subsystem-internal functions; changes here ripple broadly through usbcore.
- The stubbed PM/ACPI helpers intentionally mask missing features at compile time, so behavior differences across configs are significant.

Study notes:
- Treat this as the internal contract for usbcore. It shows which responsibilities live outside `usb.c`, especially hub/configuration/PM separation.
- The presence of many `extern` hooks with config-specific stubs is a cue that behavior must be read alongside Kconfig/`CONFIG_*` state.

## `sources/bpf-next/drivers/usb/dwc2/Kconfig`
Purpose: build-time feature matrix for the Synopsys DesignWare USB2 DWC2 controller driver, including role selection and optional diagnostics.

Important symbols/configuration:
- `USB_DWC2` is the top-level tristate; depends on `HAS_DMA`, `HAS_IOMEM`, and at least one of `USB` or `USB_GADGET`; selects `USB_ROLE_SWITCH`.
- Role choice:
  - `USB_DWC2_HOST`
  - `USB_DWC2_PERIPHERAL`
  - `USB_DWC2_DUAL_ROLE`
- Transport attachment: `USB_DWC2_PCI` builds the PCI wrapper and selects `NOP_USB_XCEIV`.
- Debug toggles: `USB_DWC2_DEBUG`, `USB_DWC2_VERBOSE`, `USB_DWC2_TRACK_MISSED_SOFS`, `USB_DWC2_DEBUG_PERIODIC`.

Dependencies/integration:
- Host/peripheral/dual-role selections directly shape which source files are built in the Makefile and which code paths in `core.h` become real versus stubbed.
- `USB_ROLE_SWITCH` selection matches the `drd.c` role-switch implementation.

Risks:
- The dependencies around built-in vs module combinations are subtle, especially `USB_GADGET=USB_DWC2` and `USB_DWC2=m` cases.
- Debug options materially change log volume and can affect troubleshooting signal/noise.

Study notes:
- This file is the canonical source for which execution modes the driver can actually compile into.
- Read it together with `Makefile` and the `IS_ENABLED(CONFIG_USB_DWC2_*)` conditionals in `core.h`.

## `sources/bpf-next/drivers/usb/dwc2/Makefile`
Purpose: maps Kconfig selections to the DWC2 object graph.

Important symbols/configuration:
- `ccflags-$(CONFIG_USB_DWC2_DEBUG) += -DDEBUG`
- `ccflags-$(CONFIG_USB_DWC2_VERBOSE) += -DVERBOSE_DEBUG`
- Core aggregate object `dwc2.o` always includes `core.o core_intr.o platform.o drd.o params.o`.
- Host-capable builds add `hcd.o hcd_intr.o hcd_queue.o hcd_ddma.o`.
- Peripheral-capable builds add `gadget.o`.
- `debugfs.o` is included whenever `CONFIG_DEBUG_FS` is non-empty.
- `dwc2_pci.o` is a separate wrapper object from `pci.o` under `CONFIG_USB_DWC2_PCI`.

Dependencies/integration:
- Confirms `drd.o` is always compiled as part of the core driver, even when final behavior may be constrained by `dr_mode` and properties.
- The compile-time `DEBUG` macro controls register dump functions in `core.c`.

Risks:
- Because `drd.o` is always present, runtime/property gating matters; code presence does not imply platform use.
- `CONFIG_DEBUG_FS` adds significant register/debug surfacing, which can affect exposure and maintenance burden.

Study notes:
- This file is the quickest way to map features to translation units before drilling into code.
- The host/peripheral split in the Makefile matches the large `#if IS_ENABLED(...)` partitions in `core.h`.

## `sources/bpf-next/drivers/usb/dwc2/core.c`
Purpose: common hardware-management layer for DWC2, shared by host and gadget sides. It handles register backup/restore, power-state transitions, core reset, PHY selection/init, mode forcing, FIFO flushing, and capability queries.

Important symbols/configuration:
- Suspend/restore state: `dwc2_backup_global_registers()`, `dwc2_restore_global_registers()`, `dwc2_restore_essential_regs()`, `dwc2_hib_restore_common()`.
- Power-state transitions delegate by current/backup mode:
  - `dwc2_enter_partial_power_down()`
  - `dwc2_exit_partial_power_down()`
  - `dwc2_enter_hibernation()`
  - `dwc2_exit_hibernation()`
- Mode control: `dwc2_force_mode()`, `dwc2_force_dr_mode()`, internal `dwc2_clear_force_mode()`, `dwc2_wait_for_mode()`, `dwc2_iddig_filter_enabled()`.
- Reset path: `dwc2_core_reset()` handles revision-specific reset completion semantics and clears gadget FIFO map to avoid stale state across mode changes.
- PHY init: `dwc2_phy_init()` dispatches to `dwc2_fs_phy_init()` or `dwc2_hs_phy_init()`, then programs ULPI/turnaround/overcurrent-related bits.
- Register dumps are gated by `#ifdef DEBUG`.

Dependencies/integration:
- Heavily depends on register definitions/macros and struct layout from `core.h`/`hw.h`.
- Delegates host/gadget-specific power flows to functions declared in `core.h` and implemented elsewhere.
- Uses runtime params (`hsotg->params`) and autodetected hardware caps (`hsotg->hw_params`) together; this is where policy meets silicon capability.

Risks:
- Many routines manipulate silicon state with strict ordering and microsecond delays; these are timing-sensitive and hardware-revision-sensitive.
- `dwc2_core_reset()` has multiple behavioral branches keyed on SNPS revision and OTG debounce state; regressions here can brick mode switching.
- The code assumes that register backup validity flags are maintained correctly; bad sequencing yields partial restores.
- Comments note known warning scenarios around host/device switches and FIFO map persistence.

Study notes:
- Read `dwc2_core_reset()` and `dwc2_phy_init()` first; they explain most bring-up complexity.
- The interplay between `hw_params` and `params` is central: hardware says what exists, params say what the driver will actually use.
- `dwc2_hw_is_otg/host/device()` are simple but foundational for understanding downstream conditionals.

## `sources/bpf-next/drivers/usb/dwc2/core.h`
Purpose: main internal API and state definition for the DWC2 driver. It defines the driver’s core structs, compile-time stubs, register access helpers, role-specific state, scheduling constants, and function contracts across the DWC2 subsystem.

Important symbols/configuration:
- Core state structs:
  - `struct dwc2_hsotg` is the master device context, carrying hardware registers, params, runtime state, host/gadget sub-state, PM state, role-switch state, and debugfs hooks.
  - `struct dwc2_core_params` defines configurable policy.
  - `struct dwc2_hw_params` records silicon/autodetected capability.
  - Backup structs: `dwc2_gregs_backup`, `dwc2_dregs_backup`, `dwc2_hregs_backup`.
- Gadget-side data structures: `dwc2_hsotg_ep`, `dwc2_hsotg_req`.
- Many `#if IS_ENABLED(CONFIG_USB_DWC2_HOST|PERIPHERAL|DUAL_ROLE)` partitions replace missing subsystems with no-op inlines.
- Register access wrappers `dwc2_readl()/dwc2_writel()` centralize optional byte swapping.
- Scheduling constants (`DWC2_HS_SCHEDULE_*`, `DWC2_LS_SCHEDULE_*`) document bandwidth accounting assumptions.

Dependencies/integration:
- Includes Linux USB, PHY, regulator, OTG, and hardware-register definitions (`hw.h`).
- This header is shared across host, gadget, interrupt, debugfs, and DRD files; nearly every DWC2 file depends on it.
- The compile-time stub model lets common code call host/gadget helpers without pervasive `#ifdef` noise.

Risks:
- `struct dwc2_hsotg` is large and cross-cutting; field misuse can easily couple unrelated subsystems.
- The config-dependent stubs mean successful compilation does not guarantee a code path is meaningful in the active build.
- Byte-swap support in MMIO helpers is global and easy to overlook during register debugging.

Study notes:
- This file is the architectural center of the DWC2 driver; understanding `dwc2_hsotg`, `dwc2_core_params`, and `dwc2_hw_params` gives most of the vocabulary needed for the rest.
- The long field comments are effectively subsystem design notes, especially for host scheduling and gadget endpoint management.

## `sources/bpf-next/drivers/usb/dwc2/core_intr.c`
Purpose: common interrupt handling shared across host/device operation, covering OTG state changes, role transitions, suspend/resume/LPM events, disconnect/session request handling, and hibernation wake logic.

Important symbols/configuration:
- Top-level IRQ entry: `dwc2_handle_common_intr()`.
- Common interrupt mask source: `GINTMSK_COMMON` and `dwc2_read_common_intr()`.
- Major handlers:
  - `dwc2_handle_otg_intr()`
  - `dwc2_handle_conn_id_status_change_intr()`
  - `dwc2_handle_session_req_intr()`
  - `dwc2_handle_wakeup_detected_intr()`
  - `dwc2_handle_usb_suspend_intr()`
  - `dwc2_handle_lpm_intr()`
  - `dwc2_handle_gpwrdn_intr()` plus `dwc_handle_gpwrdn_disc_det()` for hibernation-only wake sources
- Uses `hsotg->op_state` and `hsotg->lx_state` as software-visible OTG/power-state machines.

Dependencies/integration:
- Calls into both host and gadget sides (`dwc2_hcd_start/connect/disconnect`, `dwc2_hsotg_disconnect`, `call_gadget(...)`, clock-gating and partial-power-down helpers).
- Relies on `core.h` compile-time stubs to keep common code buildable under host-only or gadget-only configs.
- Queues OTG work (`hsotg->wq_otg`, `wf_otg`) instead of doing all mode-change work in interrupt context.

Risks:
- Locking is delicate: several handlers intentionally drop `hsotg->lock` before invoking host/gadget transitions.
- Some branches are highly timing-sensitive (`udelay`, timers, wakeup windows, LPM checks).
- Hibernation and GPWRDN handling bypass normal `gintsts` flow and are easy to regress because they execute only in deep power states.
- Several comments document interrupt races, especially SOF disable during host/device role switches.

Study notes:
- Start with `dwc2_handle_common_intr()` to see dispatch order, then trace suspend/wakeup and OTG handlers.
- `op_state` and `lx_state` transitions are more informative than raw register bits for understanding behavior.
- This file is where compile-time host/gadget support becomes a runtime state machine.

## `sources/bpf-next/drivers/usb/dwc2/debug.h`
Purpose: tiny wrapper header for DWC2 debugfs support.

Important symbols/configuration:
- Exposes `dwc2_debugfs_init()` and `dwc2_debugfs_exit()` when `CONFIG_DEBUG_FS` is enabled.
- Otherwise provides inline no-op stubs.

Dependencies/integration:
- Included by code that wants optional debugfs support without carrying local `#ifdef CONFIG_DEBUG_FS`.

Risks:
- Minimal by itself; behavior differences are entirely config-driven.

Study notes:
- This file mainly exists to normalize call sites and reduce preprocessor clutter elsewhere.

## `sources/bpf-next/drivers/usb/dwc2/debugfs.c`
Purpose: exposes DWC2 runtime internals through debugfs, including driver parameters, hardware parameters, role mode, register dumps, gadget endpoint state, FIFO layout, and USB test mode control.

Important symbols/configuration:
- Gadget-mode debug nodes under peripheral-capable builds:
  - `testmode` file with `testmode_write()` / `testmode_show()`
  - `state`, `fifo`, and per-endpoint files via `state_show()`, `fifo_show()`, `ep_show()`
- Generic nodes:
  - `params`
  - `hw_params`
  - `dr_mode`
  - `regdump` via `debugfs_regset32`
- `dwc2_regs[]` is a large static register catalog spanning common, device, and host register banks.

Dependencies/integration:
- Uses `usb_debug_root` as parent directory, aligning with broader USB debugfs layout.
- Pulls data directly from `hsotg->params`, `hsotg->hw_params`, endpoint arrays, and MMIO register space.
- `dwc2_debugfs_init()` allocates a `debugfs_regset32` with device-managed memory and installs the node tree; `dwc2_debugfs_exit()` removes it recursively.

Risks:
- Register dumps intentionally read registers from both host and device banks even though that can trigger mode mismatch interrupts; comments say accesses are ignored by hardware, but this is still a sharp edge.
- `testmode_write()` trusts string prefixes in a fixed buffer and does not explicitly NUL-terminate after `copy_from_user`; it relies on bounded `strncmp`, which is acceptable but subtle.
- Exposing full register state is powerful for debugging but broad in scope.

Study notes:
- This file is a practical map of what state maintainers expect to inspect during failures.
- `params_show()` and `hw_params_show()` are especially useful for understanding which policy knobs differ from silicon capabilities on a given platform.

## `sources/bpf-next/drivers/usb/dwc2/drd.c`
Purpose: dual-role/role-switch support for DWC2, implementing software override of OTG session-valid signals and integrating with the Linux `usb_role_switch` framework.

Important symbols/configuration:
- Override macro/helper: `dwc2_ovr_gotgctl()`, plus `dwc2_ovr_init()`, `dwc2_ovr_avalid()`, `dwc2_ovr_bvalid()`.
- Role-switch callback: `dwc2_drd_role_sw_set()`.
- Lifecycle hooks: `dwc2_drd_init()`, `dwc2_drd_suspend()`, `dwc2_drd_resume()`, `dwc2_drd_exit()`.

Dependencies/integration:
- Enabled only when firmware exposes `usb-role-switch`; uses `usb_role_switch_register()` and stores the handle in `hsotg->role_sw`.
- Coordinates with common core mode forcing (`dwc2_force_mode()`), gadget connect/disconnect helpers, clock enable/disable, and interrupt masking for `CONIDSTSCHNG`.
- Uses `role_sw_default_mode` to turn `USB_ROLE_NONE` into a platform-defined host or peripheral idle role.

Risks:
- Role switching writes GOTGCTL session-valid overrides directly; incorrect sequencing can desynchronize software state from cable/PHY reality.
- The callback handles a corner case where the peripheral-only clock may be disabled before `udc_start`; this is a fragile bring-up dependency.
- Returning `-EALREADY` internally is normalized into success-like behavior via the `already` flag; callers need to understand that “no change” is not an error path here.
- Interaction with suspend/clock-gating and test mode adds statefulness beyond simple role toggling.

Study notes:
- This is the visible bridge between generic DRD policy and DWC2 hardware override bits.
- The suspend/resume helpers show that role-switch state is not fully self-restoring from hardware; software replays override state on resume.
