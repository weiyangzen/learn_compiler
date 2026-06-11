# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_logger.h

Source group: `group-001411-d8c6990abe42`
Grouped report: `Docs/researches/groups/group-001411-d8c6990abe42_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dml_logger.h`
- Purpose: tiny macro bridge from DML code to the AMD display logging backend.
- Important symbols: `dml_print(...)` and `DTRACE(...)` both expand to `DC_LOG_DML(...)`; `DC_LOGGER` aliases `mode_lib->logger`.
- Dependencies: assumes the build environment provides `DC_LOG_DML` and that many call sites have a `mode_lib` variable in scope.
- Integration role: unifies normal prints and trace prints under the same logging primitive, which is why the calculator/debug code can emit extensive diagnostics without knowing the backend.
- Risks: purely macro-based, so scope assumptions are implicit and misuse is caught only at compile time.
- Study notes: there is no distinction between trace and non-trace at this layer; both names currently map to the same logger call.
