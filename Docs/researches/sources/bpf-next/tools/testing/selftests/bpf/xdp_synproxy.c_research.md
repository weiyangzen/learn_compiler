# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_synproxy.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_synproxy.c`
Purpose: user-space manager for attaching/detaching an XDP or TC syncookie program, discovering its maps by program ID, updating allowed ports/TCP-IP option values, and optionally printing SYNACK counters continuously. Important symbols are CLI parsing (`--iface/--prog/--mss4/--mss6/--wscale/--ttl/--ports/--single/--tc`), attach path `syncookie_attach()`, map discovery through `bpf_prog_get_info_by_fd`, and signal-driven cleanup using saved program ID. Integration role: operational companion to a kernel/BPF syncookie program, not the packet path itself. Risks/study notes: attachment state is inferred dynamically and cleanup behavior differs for TC vs XDP; map name coupling (`values`, `allowed_ports`) is hard-coded.
