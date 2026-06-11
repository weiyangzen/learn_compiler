# Research: sources/bpf-next/samples/bpf/lwt_len_hist.sh

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/lwt_len_hist.sh`
Shell harness that creates a network namespace and veth pair, attaches `lwt_len_hist.bpf.o` to a route with `encap bpf`, runs `netperf`, dumps trace output, invokes `./lwt_len_hist` to read the pinned histogram, then cleans up. Dependencies are root privileges, `ip`, `netperf/netserver`, bpffs pinned-map conventions, and kernel LWT-BPF support. Integration role is full end-to-end demo orchestration. Risks are hard-coded names/paths and broad cleanup commands like removing `/sys/fs/bpf/tc/globals/lwt_len_hist_map`.
