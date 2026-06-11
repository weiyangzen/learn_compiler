## `sources/bpf-next/drivers/usb/core/message.c`
- Purpose: central synchronous USB messaging layer plus a large amount of usbcore state-management logic. It wraps URB submission for blocking control/bulk/interrupt I/O, implements scatter-gather helpers, string/descriptor fetches, endpoint/interface/configuration changes, async set-config work, and CDC functional-descriptor parsing.
- Important symbols: `usb_start_wait_urb()` is the core blocking wait helper; `usb_control_msg*()`, `usb_bulk_msg*()`, `usb_interrupt_msg()` are exported synchronous APIs; `usb_sg_init()/wait()/cancel()` implement multi-URB SG I/O; `usb_get_descriptor()`, `usb_string()`, `usb_cache_string()` handle descriptor/string retrieval with retries and quirks; `usb_set_interface()`, `usb_set_configuration()`, `usb_reset_configuration()` drive device reconfiguration; `cdc_parse_cdc_header()` parses CDC class-specific descriptors into `usb_cdc_parsed_header`.
- Dependencies/configuration: heavily depends on URB helpers, host-controller bandwidth/LPM hooks (`usb_hcd_alloc_bandwidth`, `usb_disable_lpm`, `usb_unlocked_enable_lpm`), sysfs interface helpers, OF/ACPI companion handling, workqueues, and quirk flags such as `USB_QUIRK_DELAY_CTRL_MSG`, `USB_QUIRK_NO_SET_INTF`, `USB_QUIRK_STRING_FETCH_255`.
- Integration role: this is the glue between drivers using simple synchronous APIs and the asynchronous HCD/URB machinery; it also owns key lifecycle transitions for interfaces/endpoints so higher-level enumeration/binding code can rely on consistent `usb_device`/`usb_interface` state.
- Risks: many paths rely on delicate lock and ordering rules around `bandwidth_mutex`, device locks, runtime LPM, and interface unregister; `usb_control_msg_recv()` treats short reads as failure (`-EREMOTEIO`); `usb_sg_*` cancellation logic assumes HCD queue-stop semantics; `usb_set_interface()` has a manual fallback for single-altsetting devices that stall `SET_INTERFACE`, which is compatibility logic rather than a spec-clean path.
- Study notes: read this file in clusters rather than top-to-bottom: blocking URB API, SG API, string/descriptor helpers, endpoint enable/disable, interface/configuration transitions, then async config and CDC parsing.

## `sources/bpf-next/drivers/usb/core/notify.c`
- Purpose: tiny USB-wide notifier hub for bus/device add/remove events.
- Important symbols: `usb_register_notify()`, `usb_unregister_notify()`, and internal dispatchers `usb_notify_add_device()`, `usb_notify_remove_device()`, `usb_notify_add_bus()`, `usb_notify_remove_bus()`.
- Dependencies: uses a `BLOCKING_NOTIFIER_HEAD`, so callbacks run in a blocking notifier chain context rather than atomic context.
- Integration role: lets other subsystems observe usbcore topology changes without direct hooks into enumeration code.
- Risks: notifier consumers must tolerate callback ordering and shared callback context; this file provides no filtering or lifetime guarantees beyond normal notifier-chain behavior.
- Study notes: event types are the `USB_DEVICE_*` and `USB_BUS_*` codes passed as the notifier action value.

## `sources/bpf-next/drivers/usb/core/of.c`
- Purpose: Open Firmware / device-tree lookup helpers for USB devices, interfaces, and port connect policy.
- Important symbols: `usb_of_get_device_node()`, `usb_of_get_interface_node()`, `usb_of_has_combined_node()`, `usb_of_get_connect_type()`.
- Dependencies: OF core, OF graph helpers, and USB descriptor fields. `usb_of_get_connect_type()` combines graph presence and child `reg` nodes to classify ports as `HOT_PLUG`, `HARD_WIRED`, `NOT_USED`, or `UNKNOWN`.
- Integration role: feeds usbcore’s device/interface `of_node` assignment and per-port `connect_type`, which later affects port power-management policy and device instantiation.
- Risks: combined-node detection is intentionally narrow: device node must exist, class must be per-interface or hub, config count must be 1, and interface count must be 1. Anything outside that falls back to per-interface node lookup.
- Study notes: the `UNKNOWN` vs `NOT_USED` distinction matters: absence of any OF port description means “unknown”, while having OF data that omits a specific port marks it unused.

## `sources/bpf-next/drivers/usb/core/offload.c`
- Purpose: tracks whether USB traffic handling has been offloaded to another entity and exposes PM-safe counters/state.
- Important symbols: `usb_offload_get()`, `usb_offload_put()`, `usb_offload_check()`, `usb_offload_set_pm_locked()`.
- Dependencies: runtime PM (`pm_runtime_get_if_active`, `pm_runtime_put_autosuspend`), device refcounting (`usb_get_dev`/`usb_put_dev`), `offload_lock`, and hub child traversal via `usb_hub_for_each_child`.
- Integration role: gives usbcore and PM code a way to prevent or account for device activity that is happening outside the normal driver-submitted URB path.
- Risks: `get/put` only succeed when the device is runtime-active and not `offload_pm_locked`; callers must handle `-EBUSY` and `-EAGAIN`. `usb_offload_check()` requires the device lock and assumes the subtree is PM-locked for correctness.
- Study notes: this is policy state, not transfer machinery; it does not itself start or stop offload, only records it.

## `sources/bpf-next/drivers/usb/core/otg_productlist.h`
- Purpose: static “targeted peripheral list” used by OTG / embedded-host logic to decide whether a device is supported.
- Important symbols: `productlist_table[]` and `is_targeted()`.
- Configuration: the list is compile-time gated by options like `CONFIG_USB_PRINTER`, `CONFIG_USB_NET_CDCETHER`, and `CONFIG_USB_TEST`.
- Dependencies/integration: uses USB ID matching fields directly instead of `usb_match_id()` because interface caches are not yet ready at the point this check runs.
- Risks: header comment is explicit that products should customize this list. The matcher is intentionally narrow and logs unsupported devices with `dev_err`; default policy may be wrong for a real product.
- Study notes: two special cases override the table: HNP test device is always rejected, OTG PET device is always accepted.

## `sources/bpf-next/drivers/usb/core/phy.c`
- Purpose: aggregates one or more generic PHY instances behind a single “USB roothub PHY” wrapper so host-controller code can manage them in lockstep.
- Important symbols: allocation helpers `usb_phy_roothub_alloc()` and `usb_phy_roothub_alloc_usb3_phy()`, lifecycle/power/mode APIs `usb_phy_roothub_init()/exit()/set_mode()/calibrate()/power_on()/power_off()/suspend()/resume()`, and connect notifications.
- Dependencies: generic PHY framework, DT `phys`/`phy-names`, devm allocation, list management. It prefers named `usb2-phy` / `usb3-phy` when present, otherwise iterates all PHY phandles by index.
- Integration role: host controllers can treat a set of PHYs as one unit during probe, runtime PM, and link state transitions.
- Risks: some operations fail-fast on the first PHY error; only `init` and `power_on` perform reverse-order rollback. `usb_phy_roothub_alloc_usb3_phy()` intentionally returns `NULL` in several “not applicable” cases, so callers must distinguish `NULL` from `ERR_PTR`.
- Study notes: the wrapper struct is reused both as list head owner and list node container; read it as “one list node per PHY, plus a top-level node used only for its `list` head”.

## `sources/bpf-next/drivers/usb/core/phy.h`
- Purpose: public internal header for the roothub-PHY wrapper API.
- Important symbols: forward declaration `struct usb_phy_roothub` and function prototypes for allocation, init/exit, mode/calibration, notify, power, suspend/resume.
- Dependencies: exposes `enum phy_mode` usage to callers without defining the struct layout.
- Integration role: lets other usbcore/HCD code use the wrapper without depending on `phy.c` internals.
- Risks: none in the header itself; semantics are entirely in `phy.c`.
- Study notes: there is no visible destructor API because allocations are devm-managed.

## `sources/bpf-next/drivers/usb/core/port.c`
- Purpose: implements `usb_port` devices, their sysfs/runtime-PM behavior, peer-port relationships, and optional Type-C connector binding.
- Important symbols: sysfs attrs like `disable`, `connect_type`, `state`, `location`, `quirks`, `early_stop`, `usb3_lpm_permit`; PM callbacks `usb_port_runtime_suspend()/resume()`; peer management `find_and_link_peer()`, `link_peers()`, `unlink_peers()`; creation/removal via `usb_hub_create_port_device()` and `usb_hub_remove_port_device()`.
- Dependencies: hub core (`hub.h`), OF connect-type helper, runtime PM, PM QoS, sysfs active-protection break/unbreak, component framework for connector binding, and optional ACPI power-manageability checks through `usb_port_allow_power_off()`.
- Integration role: turns each hub port into a first-class device with policy knobs and PM state, and coordinates USB2/USB3 companion-port behavior so powering down one side does not break superspeed routing.
- Risks: many sysfs store/show paths take hub refs, interface autosuspend refs, and device locks to avoid disconnect deadlocks; peer-link logic can permanently set global `usb_port_block_power_off` if pairing is inconsistent, degrading PM for the whole subsystem; runtime suspend/resume depends on delicate coordination with reconnect debounce and child wakeups.
- Study notes: the “peer” concept is central for USB2/USB3 companion ports. Location-based pairing takes precedence over default positional pairing.

## `sources/bpf-next/drivers/usb/core/quirks.c`
- Purpose: defines static USB quirk tables, dynamic quirk overrides from a module/device parameter, and helpers to detect apply-time quirks.
- Important symbols: `quirks_param_set()` parses `quirks=VID:PID:flags[, ...]`; static tables `usb_quirk_list`, `usb_interface_quirk_list`, `usb_amd_resume_quirk_list`, `usb_endpoint_ignore`; detection helpers `usb_detect_quirks()`, `usb_detect_interface_quirks()`, `usb_endpoint_is_ignored()`.
- Dependencies/configuration: uses `device_param_cb` to expose the writable `quirks` parameter; dynamic flags map single-letter codes to `USB_QUIRK_*` bits. Static matching can be device-wide or interface-aware.
- Integration role: centralizes all enumeration-time/device-policy compatibility workarounds, including persist defaults and endpoint filtering for broken descriptors.
- Risks: dynamic quirks are XORed into static quirks, so the parameter can both add and clear bits; interface quirk matching walks only altsetting 0 of each interface cache; parser silently ignores unknown dynamic flag letters.
- Study notes: device quirks apply early, interface quirks later after configuration descriptors are available. `USB_QUIRK_ENDPOINT_IGNORE` is implemented by a separate address-specific table.

## `sources/bpf-next/drivers/usb/core/sysfs.c`
- Purpose: exposes USB device and interface state to sysfs, including descriptors, strings, configuration control, authorization, power management, and binary descriptor dumps.
- Important symbols: device attrs like `bConfigurationValue`, `authorized`, `remove`, `quirks`, `persist`, `autosuspend`, `usb2_hardware_lpm`, `usb3_hardware_lpm_u1/u2`; binary attrs `descriptors` and `bos_descriptors`; interface attrs like `modalias`, `supports_autosuspend`, interface `authorized`, `wireless_status`; setup helpers `usb_create_sysfs_dev_files()` / `usb_remove_sysfs_dev_files()` and `usb_create_sysfs_intf_files()` / `usb_remove_sysfs_intf_files()`.
- Dependencies: usbcore locking helpers, runtime PM, sysfs group merge/unmerge APIs, `usb_cache_string()`, quirk flags, OF node exposure, and root-hub-specific HCD authorization defaults.
- Integration role: this is the primary user-visible control/inspection surface for usbcore policy and descriptor data; it also connects interface authorization and wireless-status updates back into device model events.
- Risks: several writable attrs directly change live policy/state (`bConfigurationValue`, `authorized`, `remove`, `persist`, LPM settings); some reads/writes break sysfs active protection specifically to avoid unregister deadlocks; visibility of some attrs depends on cached strings or BOS presence.
- Study notes: string/interface attrs are lazily exposed only when backing data exists. Binary `descriptors` concatenates device descriptor first, then raw config descriptors.

## `sources/bpf-next/drivers/usb/core/trace.c`
- Purpose: tracepoint definition unit for usbcore.
- Important symbols: `#define CREATE_TRACE_POINTS` followed by `#include "trace.h"`.
- Dependencies: standard Linux tracepoint generation pattern.
- Integration role: causes actual tracepoint objects for `trace.h` declarations to be emitted in exactly one translation unit.
- Risks: none here; correctness depends on matching include guards/macros in `trace.h`.
- Study notes: this file is intentionally tiny because all semantic content lives in the header.

## `sources/bpf-next/drivers/usb/core/trace.h`
- Purpose: declares usbcore trace events for logging selected `usb_device` lifecycle/state transitions.
- Important symbols: event class `usb_core_log_usb_device` and concrete events `usb_set_device_state` and `usb_alloc_dev`.
- Dependencies: Linux tracepoint macros, `usb_speed_string()`, `usb_state_string()`, and `dev_name()`.
- Integration role: provides structured tracing for device name, speed, state, available bus power, and authorization status without hardcoding printk paths.
- Risks: current coverage is narrow; only two events are defined in this subset.
- Study notes: trace output format is `"usb %s speed %s state %s %dmA [%s]"`, which is useful when correlating enumeration and authorization changes.

## `sources/bpf-next/drivers/usb/core/urb.c`
- Purpose: core URB object lifecycle, anchoring, validation, submission, and cancellation utilities.
- Important symbols: allocation/refcount APIs `usb_init_urb()`, `usb_alloc_urb()`, `usb_free_urb()`, `usb_get_urb()`; anchor APIs `usb_anchor_urb()`, `usb_unanchor_urb()`, `usb_kill_anchored_urbs()`, `usb_poison_anchored_urbs()`, `usb_wait_anchor_empty_timeout()`, `usb_get_from_anchor()`, `usb_scuttle_anchored_urbs()`; validation/submission `usb_pipe_type_check()`, `usb_submit_urb()`; teardown `usb_unlink_urb()`, `usb_kill_urb()`, `usb_poison_urb()`, `usb_block_urb()`.
- Dependencies: HCD entry points (`usb_hcd_submit_urb`, `usb_hcd_unlink_urb`), KMSAN instrumentation, endpoint descriptor helpers, wait queues, scatterlists, and kref/list primitives.
- Integration role: this is the core contract between USB drivers and host-controller drivers. It normalizes URB shape and semantics before handoff to HCDs and provides standardized shutdown behavior.
- Risks: `usb_submit_urb()` performs extensive sanity checking and silently rewrites some fields like interval and direction flags; periodic scheduling semantics are complex; kill/poison/block rely on `urb->reject` and `use_count` ordering barriers, so misuse around completions can cause subtle bugs.
- Study notes: anchor APIs are not just bookkeeping; they also coordinate wait/wakeup behavior and mass cancellation patterns used heavily during disconnect and PM transitions.

## `sources/bpf-next/drivers/usb/core/usb-acpi.c`
- Purpose: ACPI companion discovery and USB-specific ACPI policy helpers for ports/devices, including power control, port topology metadata, USB4 devlinks, and LPM capability overrides.
- Important symbols: `usb_acpi_power_manageable()`, `usb_acpi_port_lpm_incapable()`, `usb_acpi_set_power_state()`, companion lookup helpers for ports/devices, `usb_acpi_add_usb4_devlink()`, `usb_acpi_register()/unregister()`.
- Dependencies: ACPI core, hub/port structures, root-hub raw-port mapping, `_UPC`, `_PLD`, `_DSM`, firmware-node references, and device links. The `_DSM` UUID `ce2ee385-00e6-48cb-9f05-2edb927c4899` function 5 disables USB3 U1/U2 for a port.
- Integration role: maps USB topology onto firmware-described objects so usbcore can inherit platform power policy, port visibility/connectability, and dependency ordering for tunneled USB3 over USB4.
- Risks: companion lookup intentionally does not handle per-interface ACPI companions for composite-device functions; `_UPC/_PLD/_DSM` data may be absent or malformed, producing fallback behavior; USB4 devlink creation is only attempted for tunneled superspeed devices directly under a root hub.
- Study notes: `port_dev->location` is treated as opaque outside this file except for nonzero validity; connect type is derived from `_UPC` connectability plus `_PLD` user visibility.
