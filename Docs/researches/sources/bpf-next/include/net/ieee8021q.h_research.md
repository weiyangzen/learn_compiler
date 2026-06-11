# Research: sources/bpf-next/include/net/ieee8021q.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/ieee8021q.h`
- Purpose: small helper API for mapping DSCP and queue counts into IEEE 802.1Q traffic-type priorities.
- Important symbols: `enum ieee8021q_traffic_type`, `SIMPLE_IETF_DSCP_TO_IEEE8021Q_TT()`, and optional helpers `ietf_dscp_to_ieee8021q_tt()` / `ieee8021q_tt_to_tc()`.
- Dependencies/integration: implementation is feature-gated by `CONFIG_NET_IEEE8021Q_HELPERS`.
- Risks/study notes: disabled-config stubs return `-EOPNOTSUPP`, so callers need fallback behavior; BE/BK ordering is noted as spec-nonintuitive.
