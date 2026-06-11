# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_trace_points.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_trace_points.c`
- Purpose: instantiates the tracepoints declared in `ivpu_trace.h`.
- Important symbols: `CREATE_TRACE_POINTS` under `#ifndef __CHECKER__`.
- Dependencies: includes only `ivpu_trace.h`.
- Integration role: single translation unit that emits tracepoint definitions for the driver.
- Risks: none visible; this file exists purely for build/link mechanics.
- Study notes: sparse/checker builds avoid tracepoint creation via the guard.
