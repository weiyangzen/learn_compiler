# Research: sources/bpf-next/arch/powerpc/include/asm/cputhreads.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cputhreads.h`
Purpose: thread/core topology helpers for SMT systems, including TLB-sibling helpers and Book3E thread control declarations. It abstracts CPU numbering assumptions.
Key symbols/config: `threads_per_core`, `threads_per_subcore`, `threads_shift`, `cpu_*thread*()` helpers, `cpu_first/last_tlb_thread_sibling()`, `get_tensr()`, `book3e_start_thread()`, `INVALID_THREAD_HWID`.
Integration/risk/study: The API assumes power-of-two, uniform threads-per-core. POWER9 big-core TLB-sharing special cases are encoded directly and should be understood before using TLB sibling helpers.
