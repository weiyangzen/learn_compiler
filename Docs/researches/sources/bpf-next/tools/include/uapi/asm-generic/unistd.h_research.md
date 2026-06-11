# Research: sources/bpf-next/tools/include/uapi/asm-generic/unistd.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/unistd.h`
- Purpose: generic Linux syscall number table plus compatibility-selection macros and alias remapping.
- Important symbols: `__SC_3264`, `__SC_COMP`, `__SC_COMP_3264`, hundreds of `__NR_*` definitions, `__NR_syscalls 472`, and the 32/64-bit alias block at the end.
- Dependencies: `<asm/bitsperlong.h>` and optional predefines like `__SYSCALL`, `__SYSCALL_COMPAT`, `__ARCH_WANT_*`.
- Integration role: primary source of syscall numbers consumed by nolibc wrappers and other tool-side low-level code.
- Risks/study notes: many numbers are conditionally present based on word size or arch feature macros, so consumers must include it in the right preprocessor environment. The final alias block is especially important for mapping generic numbering onto user-facing names like `__NR_fstat` or `__NR_mmap`.
