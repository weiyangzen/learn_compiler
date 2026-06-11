# Research: sources/bpf-next/include/net/inet_dscp.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_dscp.h`
- Purpose: strict DSCP-only helper type and conversions that intentionally exclude ECN bits.
- Important symbols: `dscp_t`, `INET_DSCP_MASK`, `INET_DSCP_LEGACY_TOS_MASK`, `inet_dsfield_to_dscp()`, `inet_dscp_to_dsfield()`, and `inet_validate_dscp()`.
- Dependencies/integration: used by flow/routing/socket code to separate policy-routing/classification DSCP handling from ECN state.
- Risks/study notes: the design prevents accidental ECN inclusion in comparisons/hashes; callers storing raw TOS/traffic-class values need explicit conversion.
