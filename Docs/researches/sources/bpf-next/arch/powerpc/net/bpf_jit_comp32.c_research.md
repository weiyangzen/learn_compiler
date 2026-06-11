# Research: sources/bpf-next/arch/powerpc/net/bpf_jit_comp32.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp32.c`
Purpose: 32-bit PowerPC eBPF JIT backend. It maps eBPF registers to PPC32 pairs/single GPRs, builds prologue/epilogue, lowers helpers/tail calls, and translates the main eBPF opcode set into emitted PPC instructions.

Important symbols/configuration: `bpf_jit_init_reg_mapping()` defines a split 64-bit-on-32-bit register model; `BPF_PPC_STACKFRAME(ctx)` and `bpf_jit_stack_offsetof()` encode frame/save layout; `bpf_has_stack_frame()` and `bpf_jit_realloc_regs()` drive save/restore and volatile/non-volatile reuse; `prepare_for_fsession_fentry()` and `store_func_meta()` support fentry/session metadata; `bpf_jit_emit_func_call_rel()` chooses direct `BL` vs loaded address call; `bpf_jit_emit_tail_call()` implements bounds/count/prog lookup; `bpf_jit_build_body()` is the main opcode selector.

Dependencies/integration: relies heavily on `bpf_jit.h` helpers/macros (`EMIT`, `PPC_LI32`, branch helpers, seen-register tracking), kernel BPF types (`struct bpf_prog`, `struct bpf_array`, `struct bpf_insn`), and verifier metadata like `fp->aux->verifier_zext`. It is the arch-specific lowering stage called after generic verifier/JIT setup.

Risks: many 64-bit eBPF ops are synthesized from 32-bit halves, so carry/sign/zero-extension paths are delicate; several operations deliberately return `-EOPNOTSUPP` (`BPF_ALU64 DIV/MOD X`, 64-bit atomics), so feature coverage is partial; probe-memory and atomic paths depend on correct extable/fixup emission; prologue/tail-call logic assumes exact stack offsets and saved register accounting.

Study notes: read it in phases: register map and frame rules first, then prologue/epilogue, then helper/tail-call emission, then `bpf_jit_build_body()` by opcode family. Watch the `verifier_zext` fast paths and the distinction between 32-bit ALU class cleanup and true 64-bit register-pair semantics.
