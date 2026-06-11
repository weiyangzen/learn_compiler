# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_de.h

Source group: `group-001651-5d5f7e0a0254`
Grouped report: `Docs/researches/groups/group-001651-5d5f7e0a0254_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_de.h`
- Purpose: inline display-engine MMIO API wrapping uncore accesses with DMC wakelock handling, tracing, and convenience helpers.
- Important symbols/configuration: `intel_de_read()`, `intel_de_write()`, `intel_de_rmw()`, `intel_de_posting_read()`, firmware/unlocked accessors (`intel_de_read_fw()`, `intel_de_write_fw()`, `intel_de_rmw_fw()`), notrace accessors, DSB write helper `intel_de_write_dsb()`, and wait-function declarations.
- Dependencies: pulls in display core types, DMC wakelock helpers, DSB support, and uncore access/tracing headers.
- Integration role: this is the main register-access boundary used by `intel_ddi.c` and much of the display subsystem. The wrapper centralizes power/wakelock accounting and separates normal serialized MMIO from explicit unlocked `*_fw` access.
- Risks: the header itself warns that unlocked MMIO is dangerous; using `*_fw` outside carefully controlled paths can violate register serialization assumptions. Since many accessors are inline, misuse propagates cheaply and widely.
- Study notes: treat the accessor families as policy levels: normal `intel_de_*` for safe register access, `*_fw` for explicit unlocked paths, and wait helpers for state convergence. This distinction matters when reviewing display code for races or power-domain bugs.
