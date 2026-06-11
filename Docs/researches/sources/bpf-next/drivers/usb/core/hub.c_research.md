# Research: sources/bpf-next/drivers/usb/core/hub.c

Source group: `group-003404-07517b1e82c1`
Grouped report: `Docs/researches/groups/group-003404-07517b1e82c1_research.md`

## `sources/bpf-next/drivers/usb/core/hub.c`
- Purpose: core USB hub driver implementation for hub probing, port event handling, device enumeration/reset, power management, suspend/resume, and USB 2/3 link power management. It is the orchestration layer between generic USB core data structures, hub class control requests, and host-controller-specific callbacks.
- Important symbols/config:
  - Global coordination: `device_state_lock`, `hub_wq`, `usb_port_peer_mutex`, `ehci_cf_port_reset_rwsem`.
  - Module params: `blinkenlights`, `initial_descriptor_timeout`, `old_scheme_first`, `use_both_schemes`.
  - Hub lifecycle: `hub_probe()`, `hub_configure()`, `hub_activate()`, `hub_quiesce()`, `hub_disconnect()`, `hub_event()`.
  - Enumeration/reset path: `hub_port_connect()`, `hub_port_init()`, `hub_port_reset()`, `hub_set_address()`, `usb_new_device()`, `usb_reset_and_verify_device()`, `usb_reset_device()`.
  - PM/LPM: `usb_device_supports_lpm()`, `usb_set_lpm_parameters()`, `usb_req_set_sel()`, `usb_enable_lpm()/usb_disable_lpm()`, `usb_port_suspend()/usb_port_resume()`.
  - Exported helpers used elsewhere: `usb_set_device_state()`, `usb_hub_clear_tt_buffer()`, `usb_remove_device()`, `usb_hub_claim_port()/release_port()`, `usb_hub_find_child()`, `usb_wakeup_notification()`, `usb_root_hub_lost_power()`.
- Dependencies/integration:
  - Talks to hubs almost entirely through class control requests (`GET_STATUS`, `SET_FEATURE`, `CLEAR_FEATURE`, descriptor fetches).
  - Relies heavily on HCD hooks in `struct hc_driver`: `address_device`, `enable_device`, `reset_device`, `update_hub_device`, `update_device`, `enable_usb3_lpm_timeout`, `disable_usb3_lpm_timeout`, `get_resuming_ports`, `relinquish_port`, `port_handed_over`.
  - Uses `struct usb_hub`/`struct usb_port` from `hub.h`; integrates with runtime PM, sysfs, OTG, Type-C attach/detach, PHY notifications, onboard device helpers, and tracing.
- Key flow notes:
  - Interrupt URB completion `hub_irq()` records changed bits, then schedules `hub_event()` on `hub_wq`.
  - `hub_event()` serializes on hub device lock, autoresumes interface, then iterates per-port through `port_event()`.
  - Port connection changes eventually funnel into `hub_port_connect_change()` and `hub_port_connect()`, which debounce, allocate a fresh `usb_device`, reset the port, read descriptors, assign address, and call `usb_new_device()`.
  - Reset/re-enumeration logic preserves descriptor immutability for already-registered devices by reading into temporary descriptors and comparing with `descriptors_changed()`.
  - USB 3.x LPM math (`MEL/PEL/SEL`) is computed bottom-up from BOS and hub descriptors, then pushed via `SET_SEL` plus parent-port timeout programming.
- Risks:
  - Extremely concurrency-sensitive: state changes are split across spinlocks, mutexes, workqueues, timers, runtime-PM barriers, and port/device locks.
  - Bitmaps are port-number based with bit 0 reserved for hub-wide events; off-by-one mistakes are easy when following callers.
  - Enumeration has multiple retry schemes, optional power-cycling, warm-reset fallback, and speed/maxpacket validation; subtle regressions can appear device-specific.
  - PM behavior is configuration-heavy (`CONFIG_PM`, OTG, autosuspend quirks, persist/reset-resume) and changes control flow substantially.
  - Several recovery paths intentionally degrade to logical disconnect/re-enumeration; this is correct but can mask the original fault source during debugging.
- Study notes:
  - Read in this order: `hub_probe()` -> `hub_configure()` -> `hub_activate()` -> `hub_irq()/hub_event()/port_event()` -> `hub_port_connect()` -> `hub_port_init()` -> `usb_new_device()`.
  - Keep track of device states (`DEFAULT`, `ADDRESS`, `CONFIGURED`, `SUSPENDED`, `NOTATTACHED`) and which transitions require `device_state_lock`.
  - For USB 3.x issues, focus on `hub_port_warm_reset_required()`, `hub_port_wait_reset()`, and LPM helpers.
