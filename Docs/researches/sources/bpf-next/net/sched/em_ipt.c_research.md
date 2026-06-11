# Research: sources/bpf-next/net/sched/em_ipt.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_ipt.c`
Purpose: ematch wrapper for selected xtables/iptables matches, letting tc reuse existing netfilter match modules.

Important symbols/configuration: `em_ipt_match` stores the selected `xt_match`, hook, nfproto, and aligned match blob. Policy requires name, hook, nfproto, and match data. Only explicitly whitelisted matches are supported here via `em_ipt_xt_matches` (`policy`, `addrtype`) plus revision-specific validators.

Dependencies: x_tables match lookup and lifecycle (`xt_request_find_match`, `xt_check_match`, module refs, optional match destructor), nf hook state setup, IPv4/IPv6 header validation, and ematch core.

Integration role: `em_ipt_change()` parses nested netlink attrs, validates supported match/revision combinations, loads the xt match module, copies match info, and runs `xt_check_match()`. `em_ipt_match()` then constructs `nf_hook_state` and calls the xt match’s `match()` callback directly. `dump()` exports the selected xt match ABI back to user space.

Risks: support is intentionally narrow; invalid hook/revision combinations are rejected in match-specific validators; match modules own extra cleanup semantics via optional `destroy()`. Runtime behavior depends on the chosen xt match’s family and expectations.

Study notes: this file is mostly a compatibility bridge. The important flow is `get_xt_match()` -> `check_match()` -> runtime `im->match->match()`.
