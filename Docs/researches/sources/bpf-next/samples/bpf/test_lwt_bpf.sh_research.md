# Research: sources/bpf-next/samples/bpf/test_lwt_bpf.sh

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/test_lwt_bpf.sh`
- Purpose: full LWT test harness that compiles `test_lwt_bpf.c`, installs route-encap BPF programs, generates traffic across namespaces/veths, and validates trace output exactly.
- Key pieces: `setup_one_veth()` builds isolated test topologies; `install_test()` adds `encap bpf` routes for `xmit`, `out`, or `in` sections; many `test_*` functions issue `ping` or `netperf` and compare filtered trace output with hard-coded expectations.
- Integration/risk/study notes: depends on `clang`, `netserver`, `netperf`, tracingfs, and root privileges; it compiles the BPF object on the fly with macro-substituted MACs/ifindex; exact trace matching makes it sensitive to kernel formatting or hook-behavior changes, but that strictness is the point of the sample.
