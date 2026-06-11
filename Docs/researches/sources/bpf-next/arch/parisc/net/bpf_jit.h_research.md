# Research: sources/bpf-next/arch/parisc/net/bpf_jit.h

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/net/bpf_jit.h`
Shared PA-RISC BPF JIT interface and instruction-encoding layer. It defines HPPA register numbers, `hppa_jit_context`, register-usage tracking macros, instruction encoding helpers/macros for 32-bit and 64-bit PA-RISC opcodes, branch/immediate bit helpers, code emission helpers, and cross-file prototypes such as `bpf_jit_build_prologue()`, `bpf_jit_emit_insn()`, and 64-bit division helpers.

Dependencies include kernel BPF core types and PA-RISC cache flush support. Integration role: it is the ABI-neutral contract used by both JIT backends and the core compiler driver. Risks/study points: many macros embed PA-RISC encoding details directly, so off-by-one/field-layout bugs are hard to audit; branch-range helpers (`relative_bits_ok`, `relative_branch_ok`) are central to convergence correctness.
