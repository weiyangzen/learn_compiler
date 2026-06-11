# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_input_xfrm.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_input_xfrm.py`
Purpose: validate symmetric RSS input transforms by checking swapped UDP src/dst ports hash to the same CPU for both IPv4 and IPv6. Important symbols are `_rss_input_xfrm_try_enable()` which inspects supported `input-xfrm` enums and tries symmetric modes, `traffic()` which uses `SO_INCOMING_CPU`, and `test_rss_input_xfrm()` which loops until enough successful paired samples are collected. Dependencies are `EthtoolFamily`, `NetdevFamily`, `NetDrvEpEnv`, `socat` on the remote host, and Python socket CPU metadata. Risks/study notes: test stability depends on at least two CPUs and repeated retries, failures during random port attempts are tolerated, and only the symmetric xfrm subset is relevant even if other transforms exist.
