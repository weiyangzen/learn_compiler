# Research: sources/bpf-next/arch/parisc/net/bpf_jit_comp32.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/net/bpf_jit_comp32.c`
32-bit PA-RISC eBPF JIT backend. It maps 64-bit BPF registers onto pairs of 32-bit HPPA regs or stack slots, builds a custom upward-growing stack frame, emits ALU/load/store/branch/call/tail-call sequences, uses millicode for 32-bit mul/div/mod and libgcc helpers for 64-bit arithmetic/shifts, and materializes prologue/epilogue logic including tail-call-counter chaining.

Dependencies are shared JIT helpers from `bpf_jit.h`, libgcc routines (`__muldi3`, `__ashldi3`, etc.), PA-RISC millicode entry points (`$$mulI`, `$$divU`, `$$remU`), and BPF verifier metadata such as `verifier_zext`. Integration-wise this is the executable translator for `CONFIG_64BIT=n`. Risks/study points: mixed register/stack register model is complex, offset adjustments for far branches are delicate, atomic BPF ops are unimplemented, and several comments indicate ABI-specific assumptions such as big-endian return-half selection.
