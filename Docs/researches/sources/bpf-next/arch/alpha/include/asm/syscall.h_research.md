# Research: sources/bpf-next/arch/alpha/include/asm/syscall.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/syscall.h`
Purpose: Alpha syscall ABI helpers for tracing/seccomp/audit paths. Key symbols: `syscall_get_arch()`, `syscall_get_return_value()`, `syscall_get_nr()/set_nr()`, argument getters/setters, `syscall_set_return_value()`, `syscall_rollback()`. Depends on `pt_regs` register layout and audit constants. Role: documents and codifies Alpha’s convention of `r0` as value and `r19/a3` as error flag. Risks/study: helpers intentionally distinguish mutable active syscall number `r1` from original `r2`.
