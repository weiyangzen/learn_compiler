# Research: sources/bpf-next/samples/bpf/hbm.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/hbm.c`
Primary userspace controller for HBM: loads a cgroup-skb BPF object, creates/joins a cgroup, writes configuration into the shared `queue_stats` map, attaches and pins the link, optionally runs a work-conserving rate-adjustment loop, dumps stats files, and can stream `trace_pipe`. Important configuration is CLI parsing (`--no_cn`, `--edt`, `-r`, `-w`, `-s`, `-t`), the pinned path `/sys/fs/bpf/hbmN`, and the `hbm_queue_stats` map contract. Dependencies are libbpf, cgroup helper utilities, `hbm.h`, sysfs `eth0` stats, and tracefs. Risks are operational assumptions: single-NIC `eth0`, root/cgroup setup, global mutable flags, and a feedback controller whose rate math is heuristic rather than robustly validated.
