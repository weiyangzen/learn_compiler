# Research: sources/bpf-next/drivers/net/wan/hdlc_cisco.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/hdlc_cisco.c`
- Purpose: Cisco HDLC encapsulation plus Cisco keepalive/address negotiation on top of the generic HDLC core.
- Important symbols/config: `struct cisco_state` tracks keepalive timers, seq/ack, and link-up state; `cisco_keepalive_send()` emits control packets; `cisco_rx()` parses `CISCO_KEEPALIVE`, `CISCO_SYS_INFO`, address request/reply, and keepalive request packets; `cisco_ioctl()` installs this protocol and validates `interval >= 1`, `timeout >= 2`.
- Dependencies: generic HDLC core (`attach_hdlc_protocol()`), IPv4 interface config via `__in_dev_get_rcu()`, timers, and netdevice dormant state APIs.
- Integration role: sets `dev->header_ops`, `hard_header_len`, and `ARPHRD_CISCO`, then relies on core carrier events to start/stop its keepalive timer.
- Risks/study notes: link state is inferred from keepalive ack progression and can flap if seq handling diverges. Only IPv4 address replies are supported. Unsupported protocols are dropped as `NET_RX_DROP`, so mixed traffic on the line must match Cisco HDLC expectations.
