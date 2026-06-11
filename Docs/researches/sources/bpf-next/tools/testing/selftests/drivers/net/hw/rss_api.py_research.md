# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_api.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_api.py`
Purpose: API-level RSS coverage, emphasizing netlink vs ioctl parity, notifications, context creation, keys, indirection tables, and flow-hash fields. Important symbols are `_ethtool_get_cfg()` which parses ioctl text into normalized names, `_ethtool_create()` for extracting created IDs, and the many `test_rxfh_*` functions covering bad netlink input, context isolation, notification emission, `hkey`, flow-hash field configuration, and RSS context create/delete events. Dependencies are `EthtoolFamily`, `NetDrvEnv`, `ethtool`, `glob` queue counting, and netlink notification subscription via `ntf_subscribe("monitor")`; integration role is control-plane contract testing rather than throughput or steering validation. Risks/study notes: tests rely on ethtool textual output formats, notification polling windows are short, and some behaviors are explicitly documenting current kernel limitations around simultaneous `input-xfrm`/`flow-hash` changes.
