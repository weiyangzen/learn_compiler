# Research: sources/bpf-next/drivers/usb/typec/altmodes/displayport.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/altmodes/displayport.c`
- Purpose: Type-C DisplayPort Alternate Mode driver implementing enter/configure/exit state machine, attention handling, HPD propagation, cable-SOP’ support, and sysfs-facing configuration controls.
- Important symbols: `struct dp_altmode`, `enum dp_state`, `dp_altmode_status_update()`, `dp_altmode_configure()`, `dp_altmode_work()`, `dp_altmode_vdm()`, sysfs attrs `configuration`, `pin_assignment`, `hpd`, `irq_hpd`.
- Dependencies: Type-C altmode APIs, PD VDO helpers, DP-specific macros (`typec_dp.h`), DRM out-of-band hotplug notifications, fwnode/property APIs.
- Integration role: registers as a `typec_altmode_driver` for `USB_TYPEC_DP_SID`, optionally coordinates with a cable plug altmode, and reports modal state changes to the Type-C core and DRM.
- Risks: state handling is asynchronous and dual-ended. `dp->state`, `pending_hpd`, and `pending_irq_hpd` exist to avoid losing HPD/IRQ events during the window before pin assignment is configured.
- Risks: configuration selection merges partner, port, and optional active-cable capabilities; bad pin-assignment computation yields failed DP negotiation or wrong USB/DP multiplexing.
- Risks: sysfs setters can issue active reconfiguration VDMs and return `-EBUSY` while state work is in progress, so userspace-visible behavior is explicitly serialized by `dp->lock`.
- Study notes: if SOP’ configuration fails, the driver drops `plug_prime` and retries without cable participation; this is a graceful downgrade path for partial implementations.
