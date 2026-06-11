# Research: sources/bcc/libbpf-tools/tcptop.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcptop.c`
User-space sampler for `tcptop`. It parses PID/cgroup/family/summary/clear/sort/rows/interval options, optionally seeds a cgroup fd map, periodically dumps and sorts `ip_map`, prints IPv4 first and then IPv6, and deletes map contents between windows. Notable study points are the adaptive PID column width from `/proc/sys/kernel/pid_max` and the leftover debug print of `bpf_map__fd`, which looks like development noise.
