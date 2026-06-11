# Research: sources/bpf-next/include/linux/hdlc.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/hdlc.h`
- Purpose: generic HDLC networking support interface between HDLC core, protocols, and hardware drivers.
- Important symbols/config: `struct hdlc_proto` protocol hooks, `hdlc_device` private per-netdev state, registration helpers for devices/protocols, allocation helper `alloc_hdlcdev()`, attach/detach/open/close/xmit APIs, and `hdlc_type_trans()`.
- Dependencies/integration: couples `net_device`, `sk_buff`, ioctl settings, and module ownership; hardware drivers expose attach/xmit while protocols plug into HDLC core.
- Risks: header explicitly separates protocol-private and hardware-driver-private responsibilities; `debug_frame()` prints raw data with `printk`, so it is clearly debugging-only.
- Study notes: `register_hdlc_device(dev)` is just `register_netdev(dev)`, showing HDLC is layered on ordinary netdev registration.
