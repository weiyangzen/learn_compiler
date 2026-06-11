# Research: sources/bpf-next/tools/perf/util/fncache.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/fncache.h`
- Purpose: declaration for filename availability caching API.
- Important symbols/config:
  - Single exported helper: `file_available(const char *name)`.
- Dependencies: none beyond C type defaults.
- Integration role: intentionally tiny public surface.
- Risks:
  - Header lacks SPDX and standard includes, relying on includers for `bool`.
- Study notes:
  - Simplicity hides the global, sticky-cache semantics from callers.
