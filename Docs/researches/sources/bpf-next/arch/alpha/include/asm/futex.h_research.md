# Research: sources/bpf-next/arch/alpha/include/asm/futex.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/futex.h`
Purpose: implements Alpha futex atomic ops and cmpxchg-inatomic on user memory. Key symbols: `__futex_atomic_op`, `arch_futex_atomic_op_inuser()`, `futex_atomic_cmpxchg_inatomic()`. Depends on `uaccess`, Alpha LL/SC (`ldl_l/stl_c`), barriers, and exception-table fixups. Risks/study: correctness depends on exception recovery and retry loops; arguments live in user memory and `access_ok()` gates only the initial range check.
