# Research: sources/bpf-next/arch/x86/net/bpf_jit_comp.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/net/bpf_jit_comp.c`
- Purpose: x86-64 eBPF JIT backend plus trampoline/dispatcher support. It turns verified BPF insns into executable x86-64, emits prologue/epilogue/tail-call machinery, prepares trampolines, patches call/jump sites, and exposes backend capability flags.
- Important symbols/configuration: `emit_code`/`EMIT*` macros are the byte-emission core; `reg2hex` and `reg2pt_regs` define BPF-to-x86 register mapping; `jit_context` tracks cleanup/tail-call labels; `do_jit()` is the main multi-pass compiler; `bpf_int_jit_compile()` manages allocation/finalization; `emit_cfi()`/`emit_fineibt()`/`emit_kcfi()` gate IBT/KCFI behavior under `CONFIG_X86_KERNEL_IBT`, `CONFIG_CALL_PADDING`, and runtime `cfi_mode`.
- Codegen details: the file handles ALU, loads/stores, sign/zero-extension, atomics, direct/indirect jumps, helper calls, tail calls, BPF-to-BPF calls, probe-memory accesses, exception tables, and special x86 mitigations (`RETPOLINE`, `SLS`, BHB clearing, LFENCE). `is_imm8_jmp_offset()` and the late `jmp_padding` passes are specifically about branch-size convergence.
- Dependencies: heavy reliance on kernel BPF core types (`struct bpf_prog`, verifier env, poke descriptors, trampoline links, BTF func models), x86 text patching (`text_poke_*`, `smp_text_poke_single`), unwind/CFI support, CPU feature detection, percpu storage, and exception-table encoding.
- Integration role: this is the arch backend implementing executable BPF programs, BPF trampolines (`arch_prepare_bpf_trampoline()`), dispatcher generation (`arch_prepare_bpf_dispatcher()`), text patching for tail-call retargeting, stack walking, private-stack support, arena/probe exception handling, and capability probes like `bpf_jit_supports_*()`.
- Risks: correctness depends on exact instruction sizing across passes, especially for conditional/unconditional branches and tail-call patch sites; many paths are conditioned by runtime CPU mitigation features; exception metadata packing must stay aligned with `ex_handler_bpf()`; register-save/restore rules differ for exception callbacks, arena mode, subprograms, and private stacks.
- Study notes: focus first on `emit_prologue()`, `do_jit()`, and `bpf_int_jit_compile()` to understand the normal compile path; then read the tail-call helpers, trampoline builders, and exception-table population blocks as separate subsystems.
