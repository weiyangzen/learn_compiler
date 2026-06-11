# Research: sources/bpf-next/drivers/net/wan/hdlc.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc.c`
- Purpose: generic HDLC core that owns protocol registration/attachment, device lifecycle glue, RX dispatch for `ETH_P_HDLC`, and carrier-change handling for WAN HDLC netdevices.
- Important symbols/config: `first_proto` is the global protocol list; `hdlc_open()/hdlc_close()` serialize protocol open/start/stop semantics; `attach_hdlc_protocol()/detach_hdlc_protocol()` manage `hdlc->proto`, per-protocol state allocation, and module refs; `hdlc_setup_dev()` resets device fields back to raw HDLC defaults.
- Dependencies: Linux netdevice notifier chain, `packet_type` RX hook, `struct hdlc_device`/`struct hdlc_proto` from `<linux/hdlc.h>`, and hardware-driver callbacks `hdlc->attach`/`hdlc->xmit`.
- Integration role: every protocol module in this directory plugs into this core via `register_hdlc_protocol()`, while hardware drivers call exported helpers like `alloc_hdlcdev()`, `hdlc_open()`, `hdlc_close()`, and `hdlc_ioctl()`.
- Risks/study notes: RX accepts only `init_net`; non-init namespaces are dropped. Protocol detach is guarded by `NETDEV_PRE_TYPE_CHANGE` notifiers, so protocol swaps can fail. State transitions depend on `state_lock` plus the documented serialization contract in the file header.
