# Research: sources/bpf-next/drivers/usb/serial/usb-wwan.h

Source group: `group-003457-fc869dd70d99`
Grouped report: `Docs/researches/groups/group-003457-fc869dd70d99_research.md`

## `sources/bpf-next/drivers/usb/serial/usb-wwan.h`
- Purpose: shared declarations and per-port/interface state for WWAN-style usb-serial drivers.
- Important symbols: exported helper prototypes (`usb_wwan_open`, `usb_wwan_write`, `usb_wwan_tiocm*`, PM helpers); constants `N_IN_URB`, `N_OUT_URB`, `IN_BUFLEN`, `OUT_BUFLEN`; `usb_wwan_intf_private` and `usb_wwan_port_private`.
- Configuration/state: interface-private flags include `suspended`, `use_send_setup`, `use_zlp`, `in_flight`, and `open_ports`; port-private state includes URB arrays, `out_busy` bitset, delayed-anchor queue, cached modem-control signals, and per-URB TX timestamps.
- Dependencies/integration: this header is the contract between `usb_wwan.c` and modem-family drivers that delegate common WWAN serial behavior to it.
- Risks: structure layout and flag semantics are effectively a local ABI inside the subsystem; drivers sharing this helper must respect its assumptions about URB counts and buffer sizes.
- Study notes: read together with `usb_wwan.c`; the header alone tells you the shared concurrency model and resource footprint.
