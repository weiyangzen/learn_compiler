# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_ctx.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/rss_ctx.py`
Purpose: broad behavioral test suite for RSS contexts, keys, indirection, queue reconfiguration, ntuple integration, persistence, and traffic separation. Important symbols include `_get_rx_cnts()` and `_send_traffic_check()` for queue-distribution assertions, `get_rss()`/`ethtool_create()` wrappers, `require_ntuple()`/`require_context_cnt()`, and a large family of tests covering main-context tuning, dynamic resizing, multi-context traffic steering, overlap, deletion ordering, busy-context deletion, queue-offset semantics, default-context rules, and ifdown/ifup persistence. Dependencies are `NetDrvEpEnv`, `EthtoolFamily`, `NetdevFamily`, `GenerateTraffic`, `ethtool`, `ip`, ntuple rules, and qstats; integration role is the most comprehensive end-to-end validation of RSS context semantics visible here. Risks/study notes: many tests reconfigure queue counts and RSS state, some are disruptive, skips encode device capability boundaries, and ordering matters because `cfg.context_cnt` is learned opportunistically from failed context creation.
