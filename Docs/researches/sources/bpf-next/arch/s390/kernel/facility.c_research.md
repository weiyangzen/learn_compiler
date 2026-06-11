# Research: sources/bpf-next/arch/s390/kernel/facility.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/facility.c`
- Caches and exports the effective STFLE facility-list size via `stfle_size()`.
- Tiny but important helper: it lazily executes `__stfle_asm()` once, caches the result with `READ_ONCE`/`WRITE_ONCE`, and feeds other facility-bit consumers.
