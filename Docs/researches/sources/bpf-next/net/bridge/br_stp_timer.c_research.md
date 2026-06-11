# Research: sources/bpf-next/net/bridge/br_stp_timer.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_stp_timer.c`
- Purpose: timer callbacks for periodic BPDU generation and STP state progression or expiry.
- Important symbols/config: `br_hello_timer_expired()`, `br_message_age_timer_expired()`, `br_forward_delay_timer_expired()`, `br_tcn_timer_expired()`, `br_topology_change_timer_expired()`, `br_hold_timer_expired()`, `br_stp_timer_init()`, `br_stp_port_timer_init()`, `br_timer_value()`.
- Dependencies/integration/risk notes: depends on bridge-lock-protected STP helpers and emits `br_ifinfo_notify()` during port state transitions. The forward-delay callback is the key asynchronous path for `LISTENING -> LEARNING -> FORWARDING`, while message-age expiry can force bridge role recalculation.
