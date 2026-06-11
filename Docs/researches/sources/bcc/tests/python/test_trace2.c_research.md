# Research: sources/bcc/tests/python/test_trace2.c

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_trace2.c`
- Purpose: minimal kprobe program counting occurrences keyed by first function argument pointer.
- Important symbols/configuration: `struct Ptr`, `struct Counters`, `BPF_HASH(stats, ..., 1024)`, `PT_REGS_PARM1(ctx)`, `lookup_or_try_init`.
- Dependencies: `<linux/ptrace.h>`.
- Integration role: standalone sample/fixture for pointer-keyed aggregation and map-update idioms.
- Risks: increments `val->stat1++` nonatomically; okay for test/demo, not for contended production use.
- Study notes: contrasts with `test_trace2.py`, which embeds a variant using `__int128`.
