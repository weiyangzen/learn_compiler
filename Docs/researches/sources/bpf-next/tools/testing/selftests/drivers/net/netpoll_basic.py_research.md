# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netpoll_basic.py

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netpoll_basic.py`
- Purpose: attempts to force `netpoll_poll_dev()` execution during netconsole transmission under congestion, then confirms it via bpftrace.
- Important symbols/config: manipulates queue counts and ring sizes with ethtool, configures dynamic netconsole targets in configfs, starts background traffic (`GenerateTraffic`), and tracks `@hits` from `kprobe:netpoll_poll_dev`.
- Integration role: combines infrastructure setup, stress generation, and observability to cover a historically untested TX-side netpoll poll path.
- Dependencies: `lib.py`, `bpftrace`, `ethtool`, configfs netconsole, `/dev/kmsg`, `NetDrvEpEnv`.
- Risks: explicitly environment/driver dependent and may xfail/skip; many timing heuristics (`sleep`, retries, iteration counts) are empirical.
- Study notes: more of an opportunistic reproduction harness than a deterministic unit test.
