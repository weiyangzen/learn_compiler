# Research: sources/binutils-gdb/gprofng/src/Dbe.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/Dbe.h`
Purpose: umbrella C-style API for the gprofng “DBE” layer. It exposes session/view/file/experiment/metric/timeline/control operations to callers without exposing class internals.

Important symbols/configuration: `Obj` is `long long`; almost every API is keyed by `dbevindex` (view index). The surface is broad: experiment lifecycle (`dbeOpenExperimentList`, `dbeDropExperiment`), file/process helpers, metric accessors, selection APIs, filter APIs, timeline APIs, collector-control APIs, and archive/path resolution hooks.

Dependencies: forward-declares `MetricList` and templated `Vector`; includes `stdio.h` and `enums.h`. Many signatures imply dependence on `DbeSession`, `DbeView`, experiments, metric trees, pathmaps, and timeline/query machinery, but those implementations are not visible here.

Integration role: this is the ABI boundary for frontends or command layers that want to drive the profiler engine in a mostly procedural way.

Risks: heavy use of raw `char*`, `Vector<void*>`, and integerly-typed enums/IDs weakens type safety. Ownership/lifetime rules are not expressed in the header. Several APIs are versioned ad hoc (`V2` suffixes), suggesting compatibility accumulation rather than a strongly factored interface.

Study notes: group functions by domain when reading implementations: experiment/session setup, metric registration/query, selection/object lookup, timeline/MP view, collector controls, filesystem/path resolution.
