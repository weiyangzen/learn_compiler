# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/nsim.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/nsim.py`
Object model for `netdevsim` bus devices and ports: `NetdevSimDev` creates/removes simulated devices, optionally reloads them into a namespace via devlink, waits for udev-visible netdevs, and materializes `NetdevSim` port objects that expose link JSON and debugfs writes. Dependencies are sysfs/debugfs, `devlink`, `udevadm`, `ip`, and JSON parsing of `ip -d -j link`; integration is support for tests that need programmable pseudo-NICs. Risks: hard reliance on kernel modules/debugfs layout, random address allocation retry on `ENOSPC`, and weak cleanup if Python object lifetime is abnormal. Study note: the constructor validates udev renaming patterns to catch mismatched port-to-ifname assumptions.
