# Research: sources/bcc/tests/cc/test_prog_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_prog_table.cc`
- Purpose: tests `prog` map support for storing program FDs.
- Important symbols/config: `BPF_TABLE("prog", int, int, myprog, 16)`, `get_prog_table`, separate BPF program compiled and loaded via `load_func("hello", BPF_PROG_TYPE_SCHED_CLS, fd)`.
- Dependencies: `BPF.h`, Catch2.
- Integration role: validates host-side insertion/removal of program FDs and bounds checking on program-array-like tables.
- Risks/study notes: only host-side operations are tested; no tail-call execution path is exercised here.
