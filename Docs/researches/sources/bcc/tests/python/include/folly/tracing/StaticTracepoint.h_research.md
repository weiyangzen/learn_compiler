# Research: sources/bcc/tests/python/include/folly/tracing/StaticTracepoint.h

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/python/include/folly/tracing/StaticTracepoint.h`
- Purpose: public wrapper selecting ELF static-tracepoint support or no-op fallbacks.
- Important symbols/config: `FOLLY_SDT`, `FOLLY_SDT_WITH_SEMAPHORE`, `FOLLY_SDT_IS_ENABLED`, `FOLLY_DISABLE_SDT`.
- Dependencies: platform macros and the ELF implementation header.
- Integration role: the stable macro surface used by the C++ test fixtures.
- Risks/study notes: probe generation silently compiles away on unsupported platforms, which can change test meaning.
