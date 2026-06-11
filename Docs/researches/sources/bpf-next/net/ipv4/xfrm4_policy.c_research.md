# Research: sources/bpf-next/net/ipv4/xfrm4_policy.c

Source group: `group-004075-cf2315678ed1`
Grouped report: `Docs/researches/groups/group-004075-cf2315678ed1_research.md`

## `sources/bpf-next/net/ipv4/xfrm4_policy.c`
- Purpose and role: AF_INET XFRM policy/dst integration, providing route lookup, source selection, dst filling, PMTU/redirect forwarding, dst ops, and per-netns sysctl setup.
- Important symbols and dependencies: `xfrm4_dst_lookup()`, `xfrm4_get_saddr()`, `xfrm4_fill_dst()`, `xfrm4_update_pmtu()`, `xfrm4_redirect()`, `xfrm4_dst_ops_template`, `xfrm4_policy_afinfo`, and per-net `xfrm4_gc_thresh` sysctl registration.
- Risks and study notes: `xfrm_dst` inherits selected route properties from an underlying `rtable`, so mismatches here affect transformed route semantics; per-netns sysctl table cloning must match lifetime of `net->ipv4.xfrm4_hdr`; study this as the policy-side counterpart to `xfrm4_state.c` and `xfrm4_output.c`.
