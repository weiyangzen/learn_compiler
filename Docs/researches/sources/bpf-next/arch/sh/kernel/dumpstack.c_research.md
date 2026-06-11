# Research: sources/bpf-next/arch/sh/kernel/dumpstack.c

Source group: `group-000882-d935b204e709`
Grouped report: `Docs/researches/groups/group-000882-d935b204e709_research.md`

## `sources/bpf-next/arch/sh/kernel/dumpstack.c`
- Purpose: stack/memory dump support; `dump_mem()` prints stack words, `show_trace()` runs the active unwinder, `show_stack()` combines raw stack dump plus symbolic trace, and `stack_reader_dump()` scans a stack for kernel text addresses.
- Integration: hooks into `asm/unwinder.h`, ftrace graph tracing, and lock-debug reporting. Risk/study: `stack_reader_dump()` is heuristic scanning, while `show_trace()` is the authoritative unwinder-facing path.
