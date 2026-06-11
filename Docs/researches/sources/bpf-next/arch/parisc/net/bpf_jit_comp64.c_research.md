# Research: sources/bpf-next/arch/parisc/net/bpf_jit_comp64.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/net/bpf_jit_comp64.c`
64-bit PA-RISC eBPF JIT backend. It uses a simpler one-register-per-BPF-register mapping, emits native 64-bit extracts/deposits/shifts, handles 32-bit ALU ops through explicit zero/sign extension, supports kfunc-capable calls, and constructs a special prologue that embeds an ELFv1-style function descriptor area for tail-call and GP-aware execution.

Dependencies are the shared HPPA encoder layer, libgcc helpers, `struct elf64_fdesc`, and verifier metadata. Integration role: main JIT translator for `CONFIG_64BIT=y`, including tail-call, call ABI marshaling, and BPF-to-HPPA control flow lowering. Risks/study points: call emission relies on function descriptors and GP loading; branch lowering intentionally pads near branches with nops for convergence; atomic operations remain unsupported.
