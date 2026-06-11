# Research: sources/bpf-next/drivers/usb/core/port.c

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/port.c`
- Purpose: implements `usb_port` devices, their sysfs/runtime-PM behavior, peer-port relationships, and optional Type-C connector binding.
- Important symbols: sysfs attrs like `disable`, `connect_type`, `state`, `location`, `quirks`, `early_stop`, `usb3_lpm_permit`; PM callbacks `usb_port_runtime_suspend()/resume()`; peer management `find_and_link_peer()`, `link_peers()`, `unlink_peers()`; creation/removal via `usb_hub_create_port_device()` and `usb_hub_remove_port_device()`.
- Dependencies: hub core (`hub.h`), OF connect-type helper, runtime PM, PM QoS, sysfs active-protection break/unbreak, component framework for connector binding, and optional ACPI power-manageability checks through `usb_port_allow_power_off()`.
- Integration role: turns each hub port into a first-class device with policy knobs and PM state, and coordinates USB2/USB3 companion-port behavior so powering down one side does not break superspeed routing.
- Risks: many sysfs store/show paths take hub refs, interface autosuspend refs, and device locks to avoid disconnect deadlocks; peer-link logic can permanently set global `usb_port_block_power_off` if pairing is inconsistent, degrading PM for the whole subsystem; runtime suspend/resume depends on delicate coordination with reconnect debounce and child wakeups.
- Study notes: the “peer” concept is central for USB2/USB3 companion ports. Location-based pairing takes precedence over default positional pairing.
