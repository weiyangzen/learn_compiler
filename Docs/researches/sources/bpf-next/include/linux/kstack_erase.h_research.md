# Research: sources/bpf-next/include/linux/kstack_erase.h

Source group: `group-003769-7e89119b433d`
Grouped report: `Docs/researches/groups/group-003769-7e89119b433d_research.md`

## `sources/bpf-next/include/linux/kstack_erase.h`
- Purpose: stack-erasure support header for wiping used kernel stack portions, apparently as part of stackleak-style hardening/metrics.
- Important symbols/config: constants are `KSTACK_ERASE_POISON` and `KSTACK_ERASE_SEARCH_DEPTH`. Under `CONFIG_KSTACK_ERASE`, helpers compute low/high erasable bounds and scan downward to find the top of the poisoned region (`stackleak_find_top_of_poison()`).
- Integration role: task initialization sets `lowest_stack`; architecture/entry code can call the declared `stackleak_erase*()` entry points and stack-depth sanitizer hook.
- Risks/study notes: correctness depends on stack layout assumptions: `STACK_END_MAGIC` at the low end and `pt_regs` at the high end are explicitly preserved. The poison search scans raw stack memory, so the chosen poison value must stay inside an unmapped “hole” per the comment.
