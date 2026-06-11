# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.h`
Purpose: public declarations for PMU helper routines and simple shared types. Important symbols/config: `union pipe`, process-sync APIs, `struct addr_range`, globals `libc` and `vdso`, and `parse_proc_maps()`. Integration role: lets tests share the helpers in `lib.c` without pulling in implementation details. Risks/study notes: `eat_cpu()`’s declared return type reinforces the semantic mismatch visible in `lib.c`.
