# Research: sources/bpf-next/net/bridge/br_cfm_netlink.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/br_cfm_netlink.c`
- Purpose: netlink attribute parsing and state export for bridge CFM configuration and status.
- Important symbols: nested `nla_policy` tables for each CFM command family, `br_cfm_parse()` dispatcher for inbound config messages, and `br_cfm_config_fill_info()` / `br_cfm_status_fill_info()` for outbound dumps.
- Parsing model: every nested parser validates mandatory attributes explicitly, zero-initializes the target config struct, decodes values with `nla_get_*` / `nla_memcpy`, then calls the corresponding `br_cfm_*` core function.
- Export model: emits one nested attribute block per MEP config/status record and per peer-MEP record. Status dumping can clear “seen” flags when `getlink` is true, making reads stateful.
- Dependencies: bridge CFM core APIs and uAPI attribute IDs; relies on rtnetlink/extack error reporting for user feedback.
- Risks/study notes: netlink schema is ABI-relevant. The state-clearing behavior in `br_cfm_status_fill_info()` means GETLINK consumers observe edge-triggered diagnostics, not just static state.
