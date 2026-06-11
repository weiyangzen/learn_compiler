# Research: sources/bpf-next/tools/testing/selftests/drivers/net/shaper.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/shaper.py`
Purpose: validates netlink shaper APIs for netdev, queue, and node scopes, including grouping, nesting, deletion semantics, and interaction with channel-count changes. Important symbols: `get_shapers()` / `get_caps()` probe base support; `set_qshapers()` and `set_nshapers()` create queue/netdev shapers after capability checks; `basic_groups()`, `qgroups()`, and `delegation()` verify hierarchy behavior; `queue_update()` checks automatic cleanup when queues disappear. Dependencies: `NetshaperFamily`, `EthtoolFamily`, `NetDrvEnv`, and `ethtool -L`. Integration role: comprehensive behavioral contract test for the shaper UAPI and its lifecycle semantics. Risks/study notes: test state is stored on `cfg` flags (`queues`, `netdev`, `groups`, `nr_queues`), so ordering matters; equality checks expect stable dump ordering.
