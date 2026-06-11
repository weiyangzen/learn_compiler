# Research: sources/bpf-next/tools/sched_ext/include/scx/bpf_arena_common.bpf.h

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched_ext/include/scx/bpf_arena_common.bpf.h`
Provides BPF-side arena-memory compatibility primitives: address-space annotations (`__arena`, `__arena_global`), fallback inline-asm `bpf_addr_space_cast()` when LLVM lacks native address-space cast support, arena page allocation kfunc declarations, and loop-control helpers (`can_loop`, `cond_break`) built around `may_goto` or raw instruction encoding. It depends on BPF feature macros, verifier-aware code generation, and newer kernel kfuncs when available. Integration role is to let sched_ext BPF code use arena-backed data structures across toolchain versions. Risks are high because this header encodes backend/compiler workarounds and raw instruction bytes; toolchain drift can break semantics subtly.
