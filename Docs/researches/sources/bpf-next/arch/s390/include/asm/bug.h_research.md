# Research: sources/bpf-next/arch/s390/include/asm/bug.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/bug.h`
Purpose/role: s390 architecture implementation of BUG/WARN metadata emission and trap generation. Major pieces are `__BUG_ASM`, `BUG()`, `__WARN_FLAGS`, `__WARN_print_arg`, the architecture `va_list` definition, and bug-entry table emission macros.

Dependencies/integration: depends on monitor-call (`mc`) trapping, compiler support for immediate strings, and generic bug infrastructure. Risks/study notes: verbose bug strings are compile-config dependent, and the warning path builds an on-stack varargs ABI contract around `struct arch_va_list`.
