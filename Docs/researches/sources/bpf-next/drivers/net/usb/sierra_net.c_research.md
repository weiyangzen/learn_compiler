# Research: sources/bpf-next/drivers/net/usb/sierra_net.c

Source group: `group-002712-9c0d4a2b4422`
Grouped report: `Docs/researches/groups/group-002712-9c0d4a2b4422_research.md`

## `sources/bpf-next/drivers/net/usb/sierra_net.c`
- Purpose: `usbnet`-based USB-to-WWAN driver for Sierra Wireless “Direct IP” modems, translating proprietary HIP-framed traffic and modem indications into Ethernet-like packets.
- Important symbols: `struct sierra_net_data` stores link state, HIP templates, work/timer state, and interface number; `parse_hip()`/`build_hip()` parse and emit the Sierra HIP header; `sierra_net_kevent()` consumes modem responses and LSI/restart/sync indications; `sierra_net_dosync()` drives modem sync/restart negotiation; `sierra_net_rx_fixup()`/`sierra_net_tx_fixup()` strip/add HIP framing; `sierra_net_bind()` validates firmware capability and configures the link.
- Dependencies: `usbnet`, USB CDC notifications and encapsulated responses, a private HIP message format, workqueues/timers, and MII-style ethtool helpers via `usbnet`.
- Integration role: plugs into `usbnet_probe()` through `sierra_net_info_direct_ip`; after bind, `sierra_net_probe()` explicitly starts status handling with `usbnet_status_start()` and kicks the sync sequence.
- Risks: protocol parsing is strict and drops packets on framing mismatch; control-response buffer is fixed at 1024 bytes; `link_up` gating in TX means traffic is dropped until modem signaling succeeds; sync handling depends on timer/work scheduling and repeated MSYNC sends; only documented/observed HIP message types are handled.
- Study notes: the driver’s “network” behavior is secondary to control-plane state management. The critical study path is response notification -> `sierra_net_kevent()` -> LSI parsing -> `usbnet_link_change()`.
