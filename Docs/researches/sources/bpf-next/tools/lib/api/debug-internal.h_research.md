# Research: sources/bpf-next/tools/lib/api/debug-internal.h

Source group: `group-004423-a2a3f4606e29`
Grouped report: `Docs/researches/groups/group-004423-a2a3f4606e29_research.md`

## `sources/bpf-next/tools/lib/api/debug-internal.h`
- Purpose: internal logging macros for libapi with configurable print backends.
- Important symbols: `__pr(func, fmt, ...)`, extern hooks `__pr_warn/__pr_info/__pr_debug`, convenience macros `pr_warn/info/debug`.
- Dependencies: `debug.h`.
- Integration role: shared internal diagnostics layer across libapi sources.
- Risks: macros prepend `"libapi: "` unconditionally and evaluate format args only if function pointer is non-null; not exported API.
- Study notes: thin indirection layer; actual defaults live in `debug.c`.
