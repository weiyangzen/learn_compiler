# Research: sources/bpf-next/net/netfilter/xt_physdev.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_physdev.c`
- Purpose: `physdev` match for bridge physical in/out interfaces and bridged-traffic predicates.
- Key symbols: `physdev_mt()` inspects `nf_bridge` metadata, physical device names, and `XT_PHYSDEV_OP_*` bitmasks; `physdev_mt_check_hooks()` prevents unsupported `--physdev-out` use in `LOCAL_OUT` unless truly bridged.
- Dependencies/integration: bridge/netfilter integration through `nf_bridge_info_exists()`, `nf_bridge_get_physindev()`, and `nf_bridge_get_physoutdev()`.
- Risks/study notes: if bridge metadata does not exist, the function resolves by invert logic rather than hard failure. `physdev_mt_check()` may autoload `br_netfilter` once with `request_module("br_netfilter")`.
