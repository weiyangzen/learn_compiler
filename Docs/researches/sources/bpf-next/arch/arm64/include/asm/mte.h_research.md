# Research: sources/bpf-next/arch/arm64/include/asm/mte.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/mte.h`
- Purpose: full arm64 MTE kernel interface for tag save/restore, page/folio tag bookkeeping, task switch hooks, userspace controls, and async fault checks.
- Key symbols/config: page flags `PG_mte_tagged`/`PG_mte_lock`, tagging helpers `set_page_mte_tagged()`, `try_page_mte_tagging()`, hugetlb equivalents, lifecycle hooks `mte_thread_switch()`, userspace controls `set_mte_ctrl()/get_mte_ctrl()`, and TFSR check helpers for async/asymmetric fault modes.
- Integration/risk/study: depends on page flags, task state, pgtable types, and optional KASAN; ordering barriers around tag visibility are the key subtlety.
