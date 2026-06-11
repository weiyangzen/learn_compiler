# Research: sources/bpf-next/samples/bpf/sock_example.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/sock_example.c`
Introductory userspace example that manually creates an array map and a raw socket-filter BPF program which increments per-protocol counters keyed by IPv4 `ip->protocol` on loopback traffic. Important pieces are the inline instruction sequence using `BPF_LD_ABS`, `BPF_FUNC_map_lookup_elem`, and atomic add, then attaching with `SO_ATTACH_BPF`. Dependencies are low-level libbpf syscalls, `bpf_insn.h`, `open_raw_sock`, and ping-generated traffic. Risk is that it is entirely manual/verifier-oriented code, so it is excellent for learning but brittle for modification.
