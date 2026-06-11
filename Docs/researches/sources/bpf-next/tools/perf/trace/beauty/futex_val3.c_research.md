# Research: sources/bpf-next/tools/perf/trace/beauty/futex_val3.c

Source group: `group-004541-cd76e1cb68c7`
Grouped report: `Docs/researches/groups/group-004541-cd76e1cb68c7_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/futex_val3.c`
Purpose: formatter for the futex `val3` argument, primarily distinguishing `FUTEX_BITSET_MATCH_ANY` from arbitrary bitsets. Important symbol is `syscall_arg__scnprintf_futex_val3`; risk/study note: the fallback numeric formatting string is `"%#xd"`, which looks unusual and is worth checking if formatting behavior around non-`MATCH_ANY` values ever seems off.
