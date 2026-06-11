# Research: sources/bpf-next/samples/bpf/fds_example.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/fds_example.c`
CLI sample for pinning/getting BPF maps or programs by filesystem path and optionally exercising them. Important symbols are the mode/flag enums, `bpf_prog_create` (either minimal inline program or ELF-loaded object), `bpf_do_map`, and `bpf_do_prog` which attaches a retrieved program to a raw socket. Dependencies are libbpf low-level object APIs, bpffs object pin/get semantics, `open_raw_sock`, and the manual instruction helpers. Integration role is tutorial coverage for persistent BPF object FDs rather than performance or tracing. Risks are assert-heavy error handling and a minimal CLI parser that accepts only a narrow set of workflows.
