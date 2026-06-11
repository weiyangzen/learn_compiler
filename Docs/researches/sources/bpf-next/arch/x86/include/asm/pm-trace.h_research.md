# Research: sources/bpf-next/arch/x86/include/asm/pm-trace.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pm-trace.h`
Defines `TRACE_RESUME()`/`TRACE_SUSPEND()` macro that emits a `.tracedata` section record containing source line/file and calls `generate_pm_trace()` when `pm_trace_enabled` is set. Integration role: lightweight power-management tracepoint mechanism tied directly to source locations. Risk: macro relies on inline asm and section layout, so it is tooling/debug-format sensitive.
