# Research: sources/bpf-next/arch/um/os-Linux/user_syms.c

Source group: `group-000899-f8004f860b9d`
Grouped report: `Docs/researches/groups/group-000899-f8004f860b9d_research.md`

## `sources/bpf-next/arch/um/os-Linux/user_syms.c`
Purpose: export a minimal set of libc/compiler-built-in symbols for loadable modules in UML. Important symbols: exports for `strstr`, and on non-x86_64 `memcpy/memmove/memset`, plus `__sprintf_chk` under fortify. Dependencies: architecture/compiler config macros and module export machinery. Integration role: patches over symbol visibility gaps caused by host-linked UML code so modules can resolve required built-ins. Risks/study notes: file explicitly warns against growing this as a generic escape hatch; exports are compatibility plumbing, not a stable subsystem API.
