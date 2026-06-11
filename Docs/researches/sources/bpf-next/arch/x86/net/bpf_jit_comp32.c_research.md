# Research: sources/bpf-next/arch/x86/net/bpf_jit_comp32.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/net/bpf_jit_comp32.c`
- Purpose: 32-bit x86 eBPF JIT backend for IA32, translating a narrower subset of BPF into 32-bit x86 machine code.
- Important symbols/configuration: `bpf2ia32` maps every BPF register to either stack scratch slots or the `BPF_REG_AX` register pair (`ESI`/`EDI`); `emit_prologue()`/`emit_epilogue()` establish the fixed stack layout; `do_jit()` is the compiler; `bpf_int_jit_compile()` performs the standard multi-pass shrink-to-fit loop.
- Codegen model: unlike x86-64, most BPF values live in stack scratch space, and helpers like `emit_ia32_mov_*`, `emit_ia32_alu_*`, `emit_ia32_*sh*_r64`, `emit_ia32_mul_*64` synthesize 64-bit behavior from 32-bit ops. Tail-call support exists via `emit_bpf_tail_call()`.
- Dependencies: uses standard PCI? no; only BPF/kernel/x86 headers, `__bpf_call_base`, retpoline thunk for indirect jumps, and verifier metadata such as `aux->verifier_zext` and kfunc BTF models (`emit_kfunc_call()`).
- Integration role: provides the legacy IA32 backend and reports `bpf_jit_supports_kfunc_call()` plus `bpf_jit_needs_zext()`.
- Risks: many instructions are explicitly unsupported (`goto notyet`), including 64-bit div/mod, atomics, pseudo-calls, and some newer features visible in the 64-bit backend. The fixed `PROLOGUE_SIZE` is checked by `BUILD_BUG_ON`, so layout changes are fragile. Branch sizing is simpler than x86-64 but still pass-sensitive.
- Study notes: compare this file against `bpf_jit_comp.c` to see which modern features never reached IA32; the stack/register mapping table is the key to understanding every helper.
