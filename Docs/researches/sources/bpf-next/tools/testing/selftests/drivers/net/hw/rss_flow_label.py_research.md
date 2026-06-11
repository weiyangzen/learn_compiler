# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_flow_label.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_flow_label.py`
Purpose: verify RSS hashing on IPv6 flow label, including that it affects IPv6 UDP distribution and never leaks into IPv4 flow-type configuration. Important symbols are `_check_system()` for prerequisites (`SO_INCOMING_CPU`, RPS/RFS off, remote `auto_flowlabels=1`), `_ethtool_get_cfg()` parsing `ethtool -n` output, `_traffic()` observing incoming CPU diversity, and the two tests toggling the `l` flow-label field. Dependencies are `socket`, `socat`, `NetDrvEpEnv`, remote sysctl reads, and ethtool flow-hash configuration. Risks/study notes: correctness depends on remote kernel auto-assigning per-socket IPv6 flow labels, CPU diversity is used as a proxy for hash diversity, and the tests are careful to restore UDP6 hashing config.
