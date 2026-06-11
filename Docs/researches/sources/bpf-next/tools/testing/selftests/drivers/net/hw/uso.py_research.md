# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/uso.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/uso.py`
Purpose: test UDP segmentation offload by sending a large UDP payload with `UDP_SEGMENT` and verifying both end-to-end byte count and minimum TX packet count. Important symbols are `_send_uso()` using the hardcoded sockopt constant `103`, `_get_tx_packets()` from `ip -s link`, and `_test_uso()` which toggles `tx-udp-segmentation` and runs remote `socat` receivers. Dependencies are `NetDrvEpEnv`, Python UDP sockets, `ethtool`, `ip`, and remote `socat`; integration role is a simple feature-on correctness check across IPv4 and IPv6. Risks/study notes: TX verification uses aggregate packet counters rather than dedicated USO stats, feature restore only happens when the test enabled it, and payload generation is random ASCII so only length, not content, is checked.
