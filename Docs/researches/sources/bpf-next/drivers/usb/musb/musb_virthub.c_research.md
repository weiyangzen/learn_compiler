# Research: sources/bpf-next/drivers/usb/musb/musb_virthub.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musb_virthub.c`
- Purpose: virtual root-hub support for host mode, including port suspend/resume/reset, disconnect handling, hub-status reporting, and class-specific hub control requests.
- Important symbols: `musb_host_finish_resume()`, `musb_port_suspend()`, `musb_port_reset()`, `musb_root_disconnect()`, `musb_hub_status_data()`, `musb_hub_control()`, and helper `musb_has_gadget()`.
- Dependencies: usbcore hub emulation API, MUSB OTG state helpers, delayed work/timers, platform hooks for VBUS and root-reset boundaries.
- Integration role: provides the `hub_status_data`, `hub_control`, `bus_suspend`, and related backing logic used by the host `hc_driver`.
- Risks: `port1_status` is the authoritative shadow state and must stay synchronized with hardware and OTG state; some behavior is intentionally simplified (single-port hub, no overcurrent reporting); `start_musb` is deferred until after lock release.
- Study notes: read together with `musb_host_setup()` and the OTG state transitions in host/gadget files to understand when root-hub requests actually start or stop the controller.
