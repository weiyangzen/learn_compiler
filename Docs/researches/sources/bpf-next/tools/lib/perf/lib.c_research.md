# Research: sources/bpf-next/tools/lib/perf/lib.c

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/perf/lib.c`
Implements exact-length I/O helpers around `read`, `write`, and `pread`, plus global `page_size`. Core logic is `ion()` looping on partial transfers/EINTR and asserting full progress with `BUG_ON`; integration is low-level support code for the library, with risks around returning raw short-read/EOF conditions and using kernel-style fatal assertions in user space.
