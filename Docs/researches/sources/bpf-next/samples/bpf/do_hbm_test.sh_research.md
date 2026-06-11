# Research: sources/bpf-next/samples/bpf/do_hbm_test.sh

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/do_hbm_test.sh`
Test harness for the Host Bandwidth Manager sample, parameterizing cgroup id, rate, qdisc/netem, congestion control, iperf3/netperf mode, ECN, stats, and debug. It mounts bpffs if needed, starts `./hbm`, moves the shell into a target cgroup, runs workload generators, aggregates throughput, optionally prints saved HBM stats files, and cleans up qdisc/BPF/netserver state. Dependencies are extensive: root privileges, cgroup v2 layout, bpffs, `hbm`, `iperf3` or `netperf`, `tc`, `sysctl`, and loopback/eth0 assumptions. Risks are shell fragility and environment coupling; several paths and interface names are hard-coded, and failure cleanup is best-effort.
