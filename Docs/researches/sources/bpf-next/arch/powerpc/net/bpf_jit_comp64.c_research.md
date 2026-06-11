# Research: sources/bpf-next/arch/powerpc/net/bpf_jit_comp64.c

Source group: `group-000838-a729f764ad4e`
Grouped report: `Docs/researches/groups/group-000838-a729f764ad4e_research.md`

## `sources/bpf-next/arch/powerpc/net/bpf_jit_comp64.c`
Purpose: 64-bit PowerPC eBPF JIT backend. It emits PPC64 code for eBPF programs, including standard programs, subprograms, exception-boundary/callback paths, arena/probe memory access, and speculation barriers.

Important symbols/configuration: `bpf_jit_init_reg_mapping()` maps eBPF registers onto native 64-bit GPRs; `bpf_has_stack_frame()`, `bpf_jit_stack_local()`, `bpf_jit_stack_offsetof()`, and `bpf_jit_stack_size()` encode normal/redzone/exception stack layouts; `emit_fp_priv_stack()` supports private per-cpu BPF stacks; `bpf_jit_emit_func_call_rel()` contains ABI- and PCREL-sensitive call lowering; `prepare_for_kfunc_call()` enforces PowerPC ABI sign/zero extension from BTF models; `bpf_jit_emit_tail_call()` implements tail-call state threading across main/subprogs; `bpf_jit_emit_atomic_ops()`, `emit_atomic_ld_st()`, and probe-mem helpers cover newer memory op families; `bpf_jit_bypass_spec_v1/v4()` and `bpf_stf_barrier` handle speculation mitigations.

Dependencies/integration: depends on `bpf_jit.h`, PPC ABI/config macros (`CONFIG_PPC_KERNEL_PCREL`, ELFv1/v2, SMP, STF barrier type), PACA/per-cpu fields, exception callback state in `codegen_context`, and verifier/BTF metadata. It is integrated as the PPC64 lowering backend and also exposes `arch_bpf_stack_walk()`.

Risks: many paths are config- and ABI-dependent, especially helper call emission and tail-call prologue skipping; exception-boundary/callback frame reuse is subtle and easy to break; arena/probe-mem ops require correct extable entries and temporary register discipline; speculation barrier emission changes control flow and can force `SEEN_FUNC`; some atomics and encodings are rejected or specialized, so behavior coverage depends on opcode and width.

Study notes: separate “ordinary JIT” from the advanced features: exception boundary/callback, arena/probe memory, and speculation barriers. The 64-bit backend is structurally simpler than PPC32 for arithmetic, but more complex in ABI, security-mitigation, and memory-access handling.
