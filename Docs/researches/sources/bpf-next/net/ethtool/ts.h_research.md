# Research: sources/bpf-next/net/ethtool/ts.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/ts.h`
- Purpose: small shared header for timestamp-provider netlink parsing.
- Important symbols: `ethnl_ts_hwtst_prov_policy[]`, `ts_parse_hwtst_provider()`.
- Dependencies/integration: shared by `tsconfig.c` and `tsinfo.c`; policy validates provider `INDEX` and bounded `QUALIFIER`.
- Risks/study notes: this file is ABI-adjacent because the attribute bounds are tied directly to `ETHTOOL_A_TS_HWTSTAMP_PROVIDER_*` and `HWTSTAMP_PROVIDER_QUALIFIER_CNT`.
