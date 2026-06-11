# Research: sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/env.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/env.py`
Purpose: environment model for driver selftests, covering local-only, endpoint-paired, and container/netkit topologies. Important symbols are `NetDrvEnvBase` env-file loading from `net.config`, `NetDrvEnv` local-or-netdevsim selection, `NetDrvEpEnv` remote endpoint resolution plus optional local namespace/netdevsim construction, `wait_hw_stats_settle()`, and `NetDrvContEnv` which creates a netkit pair, namespace routing, tc clsact attachment, and writes `.bss` state into `nk_forward.bpf.o`. Dependencies are `ip`, `ethtool`, `bpftool`, `NetNS`, `NetdevSimDev`, `Remote`, rtnetlink YNL families, `/proc/sys/net/ipv6/*`, and direct filesystem state under `/sys`; integration role is the core harness on which nearly every Python test depends. Risks/study notes: cleanup is complex and stateful, container mode mutates host IPv6 forwarding/RA policy, `NetDrvContEnv` assumes `.bss` layout ordering in `nk_forward.bpf.c`, and remote-interface resolution can fail if multiple interfaces match configured addresses.
