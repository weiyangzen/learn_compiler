# Research: sources/bpf-next/arch/sparc/net/bpf_jit_comp_64.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/net/bpf_jit_comp_64.c`
Purpose: sparc64 eBPF JIT compiler, including 64-bit constant synthesis, branch lowering, prologue/epilogue generation, helper calls, tail calls, and atomic ops. Important symbols: `jit_ctx`, `bpf2sparc[]`, large family of `emit_*` helpers, `emit_loadimm64()`, `emit_compare_and_branch()`, `build_prologue/body/epilogue()`, `emit_tail_call()`, and `bpf_int_jit_compile()`. Dependencies/integration: uses core eBPF verifier metadata (`prog->aux`, zext expectations, line info), `bpf_jit_binary_alloc/lock_ro`, SPARC hwcap for CBCOND, TLB type for icache flushing, and in-kernel helper base `__bpf_call_base`. Risks/study notes: constant materialization is one of the most architecture-specific pieces; convergence may take many passes, some atomics only implement `BPF_ADD`, and function JITs can defer final RO-locking until an extra pass.
