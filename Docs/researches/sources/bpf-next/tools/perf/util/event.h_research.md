# Research: sources/bpf-next/tools/perf/util/event.h

Source group: `group-004551-0291704f46ad`
Grouped report: `Docs/researches/groups/group-004551-0291704f46ad_research.md`

## `sources/bpf-next/tools/perf/util/event.h`
Public event-side definitions for perf user space: sample mask constants, `PRI_l*64` compatibility macros, callchain and branch flag definitions, synthesized-event IDs and raw payload structs, helper macros for raw-data alignment, event-processing/printing prototypes, and guest/cpumode inline helpers.  
Study notes/risk: the synthesized-event structs are ABI-shaped around 8-byte aligned `PERF_SAMPLE_RAW` payloads with an explicit 4-byte padding convention, and helpers like `perf_synth__raw_data(void *p) { return p + 4; }` rely on GNU-style `void *` arithmetic rather than strict standard C.
