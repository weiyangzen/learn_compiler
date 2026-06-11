# Research: sources/bpf-next/arch/openrisc/include/asm/smp.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/smp.h`
- Purpose: SMP CPU-ID helpers and IPI/TLB-call plumbing declarations.
- Important symbols: `raw_smp_processor_id()`, `hard_smp_processor_id()`, `set_smp_cross_call()`, `handle_IPI()`.
- Dependencies/integration: uses `current_thread_info()->cpu` and `mfspr(SPR_COREID)`; implemented mainly in `kernel/smp.c`.
- Risks/study notes: `raw_smp_processor_id()` assumes `thread_info.cpu` stays authoritative; hard vs raw IDs can diverge if logical/physical mappings change.
