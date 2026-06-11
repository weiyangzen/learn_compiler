# Research: sources/bpf-next/arch/parisc/net/bpf_jit_core.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/parisc/net/bpf_jit_core.c`
Common PA-RISC BPF JIT driver. It iteratively estimates instruction offsets, invokes backend body/prologue/epilogue emitters until instruction counts converge, allocates executable image memory via `bpf_jit_binary_alloc()`, finalizes RO+icache state, fills JIT line info, and exposes helper division routines used by the backends.

Dependencies are kernel BPF JIT infrastructure and the backend hooks declared in `bpf_jit.h`. Integration role: architecture entrypoint `bpf_int_jit_compile()` and policy point `bpf_jit_needs_zext()`. Risks/study points: convergence depends on stable branch sizing and prologue length; extra-pass handling for subprograms is subtle; extable sizing is reserved but no arch-specific exception emission is visible here.
