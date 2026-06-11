# Research: sources/bpf-next/arch/powerpc/kernel/trace/Makefile

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/trace/Makefile`
- Purpose: selects PowerPC tracing objects and disables instrumentation on sensitive ftrace code.
- Important symbols/config: `CONFIG_FUNCTION_TRACER` picks either patchable-entry or classic PPC64 implementations; `CONFIG_TRACING` adds `trace_clock.o`; `CONFIG_PPC64`/`CONFIG_PPC32` choose `obj64-y` vs `obj32-y`.
- Integration/risk/study notes: GCOV/KCOV/KCSAN/UBSAN are disabled for ftrace objects because self-instrumenting code patchers are fragile. Build selection here explains why both `ftrace.c` and `ftrace_64_pg.c` coexist.
