# Research: sources/bpf-next/arch/arm64/net/bpf_jit_comp.c

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/net/bpf_jit_comp.c`
- Purpose: full ARM64 eBPF JIT backend, including instruction selection, prologue/epilogue generation, tail calls, atomics, exception fixups, trampolines, and text patching.
- Key symbols: `bpf2a64[]` maps BPF regs to A64 regs; `jit_ctx` tracks multi-pass emission state; `build_prologue()`, `build_body()`, `build_epilogue()`, `build_insn()` are the core pipeline; `bpf_int_jit_compile()` orchestrates passes and finalizes RX/RW images.
- Dependencies/integration: tightly coupled to kernel BPF core (`struct bpf_prog`, verifier env, extable, trampoline helpers), ARM64 instruction encoders/macros, BTI/PAC/KCFI config, per-cpu/private stack support, and text patching APIs.
- Risks: many config- and CPU-capability-dependent paths; jump sizing depends on multi-pass offsets; probe/arena exception metadata must stay in sync with `ex_handler_bpf`; private-stack guard logic and trampoline patching are correctness-critical.
- Study notes: useful seams are helper emitters (`emit_*`), atomic lowering (`emit_lse_atomic` vs `emit_ll_sc_atomic`), extable encoding, and the split between compile-time JIT and runtime patching (`bpf_arch_text_poke`).
