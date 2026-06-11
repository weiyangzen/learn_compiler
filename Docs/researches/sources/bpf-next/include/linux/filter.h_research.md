# Research: sources/bpf-next/include/linux/filter.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/filter.h`
- Purpose: the main in-kernel BPF execution/JIT/filter support header, spanning instruction builders, program execution helpers, BPF runtime/JIT APIs, skb/XDP helpers, and classic filter compatibility.
- Important symbols: huge macro set for encoding eBPF instructions (`BPF_MOV*`, `BPF_LDX_MEM`, `BPF_CALL_*`, etc.), helper-definition macros `BPF_CALL_x`, runtime structs like `sock_fprog_kern`, `bpf_binary_header`, `sk_filter`, redirect context structs, and execution helpers like `bpf_prog_run()`, `bpf_prog_run_save_cb()`, `__bpf_xdp_redirect_map()`.
- Dependencies/integration: touches networking, verifier/JIT, scheduler timing, kallsyms, memory permissions, XDP, classic socket filters, per-task BPF network context, and many config gates (`CONFIG_BPF_JIT`, `CONFIG_NET`, `CONFIG_BPF_SYSCALL`, `CONFIG_INET`).
- Risks/study notes: this header encodes both ISA-construction rules and runtime invariants, so it is ABI- and arch-sensitive. Many helpers assume migration/preemption state. The per-task `bpf_net_context` lazy-init flags are subtle. JIT memory-permission helpers (`set_memory_ro[x]`) are security-sensitive and config-dependent.
