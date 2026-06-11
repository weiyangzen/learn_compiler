# Research: sources/bpf-next/net/bridge/br_stp_bpdu.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_stp_bpdu.c`
- Purpose: emits and parses STP BPDUs over LLC, connecting wire-format frames to the internal STP state machine.
- Important symbols/config: `br_send_bpdu()`, `br_send_config_bpdu()`, `br_send_tcn_bpdu()`, `br_stp_rcv()`, `br_set_ticks()`, `br_get_ticks()`, and constants `STP_HZ` / `LLC_RESERVE`.
- Dependencies/integration/risk notes: depends on LLC helpers, bridge netfilter output hook (`NF_HOOK(NF_BR_LOCAL_OUT)`), port lookup via `br_port_get_check_rcu()`, and callbacks into `br_received_config_bpdu()` / `br_received_tcn_bpdu()`. Manual byte packing/parsing makes this file binary-format sensitive; BPDU-guard behavior is also enforced here on receive.
