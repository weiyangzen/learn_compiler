# Research: sources/bpf-next/arch/x86/lib/memcpy_32.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/memcpy_32.c`
Simple 32-bit visible wrappers that export `memcpy` and `memset` by delegating to `__memcpy` and `__memset`. It undefines builtin names first to ensure out-of-line symbol definitions. Integration role is symbol export/shim, not implementation logic. Risk is minimal.
