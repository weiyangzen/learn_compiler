# Research: sources/bpf-next/tools/perf/util/powerpc-vpadtl.c

Source group: `group-004558-5dc18739747e`
Grouped report: `Docs/researches/groups/group-004558-5dc18739747e_research.md`

## `sources/bpf-next/tools/perf/util/powerpc-vpadtl.c`
Auxtrace decoder for PowerPC VPA Dispatch Trace Log data. It defines per-session state (`struct powerpc_vpadtl`), per-CPU queue state, auxtrace heap/queue setup, dump mode, timestamp reconstruction from timebase fields, and synthesis of `PERF_RECORD_SAMPLE` events from DTL entries. Dependencies include perf auxtrace infrastructure, session/event delivery, machine/thread metadata, and PowerPC record layout from `powerpc-vpadtl.h`. Integration role: once `PERF_RECORD_AUXTRACE_INFO` identifies this auxtrace type, the file installs callbacks into `session->auxtrace` and interleaves decoded VPA data with ordered perf events. Visible risks: timestamp conversion uses floating point, queue state is subtle, and `powerpc_vpadtl_sample()` sets `sample.raw_size = sizeof(record)` even though `record` is a pointer, which is worth verifying first when studying correctness.
