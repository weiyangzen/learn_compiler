# Research: sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/load.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/load.py`
Purpose: traffic-generation utilities shared by tests. Important symbols are `Iperf3Runner`, which creates bound `iperf3` server/client commands and computes average Gbps from the stable middle of 10 JSON intervals, and `GenerateTraffic`, which starts long-lived 16-stream iperf traffic, waits for RX packet ramp-up, and later waits for client teardown by scanning remote `/proc/net/tcp*`. Dependencies are `cmd`, `wait_port_listen`, `ip`, `rand_port`, remote command execution, and `iperf3`. Risks/study notes: `GenerateTraffic` is intentionally coarse and packet-based, `_wait_client_stopped()` relies on a regex over procfs hex ports, and `measure_bandwidth()` raises if JSON intervals are unexpectedly short.
