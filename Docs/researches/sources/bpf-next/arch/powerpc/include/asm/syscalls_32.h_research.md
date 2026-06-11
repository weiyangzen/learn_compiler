# Research: sources/bpf-next/arch/powerpc/include/asm/syscalls_32.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/syscalls_32.h`
- 32-bit compatibility ABI structure header for use on PPC64 kernels and compat paths.
- It defines `pt_regs32`, `sigcontext32`, `mcontext32`, and `ucontext32`, including embedded 32-bit greg/fpreg/vector/vsr layouts and compat pointers/stacks/sigsets.
- Integration role is signal, ptrace, syscall-compat, and context-switch/user ABI translation for 32-bit tasks.
- Risks/study notes: these are user-visible ABI layouts, so alignment attributes and padding fields are significant; comments note a glibc 1024-bit signal-mask mismatch with the kernel’s 64-bit mask plus extension storage.
