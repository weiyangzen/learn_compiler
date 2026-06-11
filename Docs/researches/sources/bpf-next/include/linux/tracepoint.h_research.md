# Research: sources/bpf-next/include/linux/tracepoint.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tracepoint.h`
- Purpose: full tracepoint registration, synchronization, macro generation, and definition framework.
- Important symbols/configuration: probe registration APIs, module iteration helpers, unregister synchronization (`tracepoint_synchronize_unregister()`), faultable/non-faultable grace-period helpers, and the large macro system for `DECLARE_TRACE*`, `DEFINE_TRACE*`, and `TRACE_EVENT` fallback declarations.
- Dependencies: SRCU, RCU, static calls, tracepoint-defs, modules, SMP.
- Integration role: generates the actual tracepoint callsites, static keys, iterator functions, static-call trampolines, module export symbols, and string registration support used by the trace event system.
- Risks: heavy macro metaprogramming means behavior changes significantly with config (`CONFIG_TRACEPOINTS`, `CONFIG_HAVE_STATIC_CALL`, syscall tracepoints); unregister safety depends on correct grace-period choice for faultable vs atomic tracepoints.
- Study notes: `__DECLARE_TRACE_COMMON` and `__DEFINE_TRACE_EXT` are the core expansion points; `tracepoint_string()` exists purely to preserve constant-string decoding for userspace readers of binary traces.
