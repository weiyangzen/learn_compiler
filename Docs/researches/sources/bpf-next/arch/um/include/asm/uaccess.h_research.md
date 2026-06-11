# Research: sources/bpf-next/arch/um/include/asm/uaccess.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/uaccess.h`
- Purpose: user-memory access policy and nofault helpers for UML.
- Important symbols: `__access_ok()`, `raw_copy_{from,to}_user()`, `__clear_user()`, `__get_kernel_nofault`, `__put_kernel_nofault`.
- Dependencies/integration: uses UML task-size bounds and fault backtracking helpers from `sysdep/faultinfo.h`.
- Risks/study notes: address validation is simple range checking against `TASK_SIZE`; nofault helpers manipulate `current->thread.segv_continue`, which is UML-specific fault-recovery state.
