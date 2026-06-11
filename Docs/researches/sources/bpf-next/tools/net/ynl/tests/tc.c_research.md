# Research: sources/bpf-next/tools/net/ynl/tests/tc.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/tc.c`
- Purpose: exercises TC qdisc and flower filter operations, including indexed-array action encoding and nested option parsing.
- Important symbols: `tc_qdisc_print()`, `flower_print()`, `tc_clsact_add/del()`, `tc_filter_add/del()`, generated setters such as `tc_newtfilter_req_set_options_flower_key_vlan_id()` and raw helper `__tc_newtfilter_req_set_options_flower_act()`.
- Dependencies: `ynl.h`, many Linux TC/UAPI headers, kselftest harness, generated `tc-user.h`.
- Integration role: strong coverage for generator support of fixed headers, nested attrs, optional substructures, indexed arrays, and binary-struct payloads in both requests and replies.
- Risks/study notes: manually zeroes allocated generated request structs with `memset`, implying callers may rely on plain-C layout and not only setter APIs. Action array indexing intentionally skips slot 0 because TC uses 1-based order while YNL indexed arrays are 0-based; that mapping is a subtle ABI edge.
