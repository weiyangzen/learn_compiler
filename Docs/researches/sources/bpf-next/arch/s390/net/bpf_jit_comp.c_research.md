# Research: sources/bpf-next/arch/s390/net/bpf_jit_comp.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/net/bpf_jit_comp.c`
- Purpose: full s390 eBPF JIT compiler plus trampoline/JIT patching support, BPF exception-table generation, helper inlining, tail calls, kfuncs, arenas, fsession, and timed-may-goto support.
- Important symbols: `struct bpf_jit` tracks passes/codegen state; EMIT macros encode s390 instructions; `bpf_jit_insn()` translates individual eBPF ops; `bpf_jit_prog()` runs passes and lays out literal pools; `bpf_int_jit_compile()` orchestrates multi-pass compile/allocation. Trampoline logic is in `struct bpf_tramp_jit`, `__arch_prepare_bpf_trampoline()`, and related helpers.
- Dependencies/config: depends on s390 instruction set/facilities, text patching, unwinder, extable (`ex_handler_bpf`), `set_memory`/ROX JIT allocation, BPF core helper APIs, trampoline runtime helpers, and speculation-thunk support.
- Integration role: architecture backend for eBPF execution and BPF trampolines on s390, including live patching through `bpf_arch_text_poke()`.
- Risks: extremely stateful multi-pass layout logic; literal pool reachability and address monotonicity are enforced by sanity checks but remain easy regression points. Exception-table accounting mutates `fp->aux->num_exentries`. Tail-call and trampoline ABIs are custom and tightly coupled to s390 calling convention.
- Study notes: the file supports probe-mode loads/stores/atomics by emitting paired extable entries. Helper calls to `bpf_get_smp_processor_id` and `bpf_get_current_task{,_btf}` are inlined from lowcore. Arena support changes addressing mode for probe/store/atomic instructions.
