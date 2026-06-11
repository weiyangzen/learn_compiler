# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_debug.h

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/inc/dml2_debug.h`
- Purpose: compile-time logging/assert macro layer for DML2.
- Important symbols: `DML_ASSERT`, log levels, `DML_LOG_*`, `DML_ASSERT_MSG`, and array/scalar logging helpers.
- Dependencies: `os_types.h` must provide `ASSERT` and `dm_output_to_console`.
- Integration role: shared tracing surface across core/top/PMO code; logging is stripped by `DML_LOG_LEVEL`.
- Risks: macro-heavy implementation can evaluate arguments multiple times and inject loop variables; logging support is compile-time, so debug visibility depends entirely on build configuration.
