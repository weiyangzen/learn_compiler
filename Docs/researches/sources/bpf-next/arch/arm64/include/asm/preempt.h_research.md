# Research: sources/bpf-next/arch/arm64/include/asm/preempt.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/preempt.h`
Purpose: arm64 preemption-count and reschedule-bit accessors over `thread_info`. Important symbols are `PREEMPT_NEED_RESCHED`, `preempt_count()`, `__preempt_count_add/sub()`, `__preempt_count_dec_and_test()`, `should_resched()`, and the `CONFIG_PREEMPT[_DYNAMIC]` dispatch macros. Risk: this depends on the exact split layout of `thread_info.preempt_count` vs `thread_info.preempt.{count,need_resched}`, and uses non-atomic read/write pairs with comments explaining why the reload path matters.
