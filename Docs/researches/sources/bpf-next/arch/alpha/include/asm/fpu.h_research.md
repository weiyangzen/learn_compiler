# Research: sources/bpf-next/arch/alpha/include/asm/fpu.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/fpu.h`
Purpose: FPCR accessors and software-status synchronization helpers. Key symbols: `rdfpcr()`, `wrfpcr()`, `swcr_update_status()`, external FP register read/write helpers. Depends on `current_thread_info()`, `TS_SAVED_FP/TS_RESTORE_FP`, `implver()`, and Alpha FP instructions. Role: mediate between live hardware FP state and saved-thread state. Risks/study: preemption is disabled around access, and EV6 status handling intentionally merges hardware exception bits into software state.
