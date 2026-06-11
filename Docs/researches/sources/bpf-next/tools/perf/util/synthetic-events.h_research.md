# Research: sources/bpf-next/tools/perf/util/synthetic-events.h

Source group: `group-004562-d33969fed3a3`
Grouped report: `Docs/researches/groups/group-004562-d33969fed3a3_research.md`

## `sources/bpf-next/tools/perf/util/synthetic-events.h`
- Purpose: public declarations for synthetic perf event generation.
- Important symbols/config: `enum perf_record_synth`, `perf_event__handler_t`, and prototypes for attribute/build-id/thread/mmap/cgroup/cpu-map/stat/sample/kernel-mmap/feature synthesis helpers.
- Dependencies: perf CPU-map types, many forward declarations, and perf sample/event abstractions.
- Integration role: shared interface used by session/record/report code to request synthetic metadata emission.
- Risks: broad surface area; many functions require correctly preallocated `union perf_event` buffers or matching `sample_type`/`read_format`.
- Study notes: the header makes clear which synthesis paths are optional via build flags, e.g. libbpf or traceevent support.
