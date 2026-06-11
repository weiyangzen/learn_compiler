# Research: sources/bpf-next/drivers/net/team/team_mode_activebackup.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_mode_activebackup.c`
Purpose: active-backup team mode selecting exactly one active egress/ingress port at a time.

- Important symbols: `struct ab_priv { active_port, ap_opt_inst_info }`, RX filter `ab_receive()`, TX path `ab_transmit()`, option `activeport`.
- Dependencies: team core’s mode API, RCU for active port pointer, option change notifications through `team_option_inst_set_change()`.
- Integration role: registers mode kind `"activebackup"` and exposes one mode-specific option allowing userspace to set the active port by ifindex.
- Risks: `ab_active_port_set()` does not itself mark the option changed; state-change notification relies on core option-setting/event paths and `ab_port_leave()` only clears on port removal. RX exact-delivery semantics mean inactive-port traffic is left for exact-match handling rather than consumed.
- Study notes: there is no automatic active-port election in visible code; selection appears userspace-driven.
