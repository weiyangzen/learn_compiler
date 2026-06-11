# Research: sources/bpf-next/tools/testing/selftests/drivers/net/queues.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/queues.py`
Purpose: validates queue enumeration, queue count changes, AF_XDP queue annotations, and queue/NAPI visibility when an interface goes down. Important symbols: `sys_get_queues()` reads `/sys/class/net/.../queues`; `nl_get_queues()` and `check_xsk()` compare netlink queue metadata against kernel/sysfs state; `addremove_queues()` uses `ethtool -L`; `check_down()` expects per-queue/NAPI lookup failures after link down. Dependencies: `NetdevFamily`, `EthtoolFamily`, shell helpers (`cmd`, `ip`, `bkg`), and `xdp_helper`. Integration role: cross-checks user-visible queue abstractions across sysfs, rtnetlink/YNL, and live queue reconfiguration. Risks/study notes: device-specific channel models (`combined` vs `rx`) are normalized only partially; tests skip aggressively when queue APIs are absent.
