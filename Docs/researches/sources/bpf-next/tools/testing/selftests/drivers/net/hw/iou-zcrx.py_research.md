# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/iou-zcrx.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/iou-zcrx.py`
Purpose: kselftest wrapper for the `iou-zcrx` userspace helper, exercising io_uring-backed zero-copy RX in normal, oneshot, and hugepage-backed large-chunk modes. Important symbols are `single()`/`rss()` setup paths, `mp_clear_wait()` for async queue cleanup, and `test_zcrx*()` variants that pin traffic to a chosen queue via RSS/ntuple state and then run local server plus remote client binaries. Dependencies are `EthtoolFamily`, `NetdevFamily`, `NetDrvEpEnv`, `ethtool`, and the deployed `drivers/net/hw/iou-zcrx` binary; integration role is end-to-end validation of queue steering plus device-memory RX setup. Risks/study notes: setup mutates ring counts, header split, RSS, ntuple rules, and `/proc/sys/vm/nr_hugepages`; cleanup is largely deferred but `mp_clear_wait()` shows kernel/provider teardown is asynchronous and timing-sensitive.
