# Research: sources/binutils-gdb/libbacktrace/nounwind.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/nounwind.c`
- Purpose: stub implementation used when no unwind library is available.
- Important symbols: `backtrace_full`, `backtrace_simple`.
- Key behavior: both functions immediately invoke `error_callback` with a fixed message and return `0`.
- Dependencies: only the public callback types and `backtrace_state` placeholder argument.
- Integration role: feature-disabled backend selected at build time to preserve API shape without stack unwinding support.
- Risks: return value `0` is the same success-like value many callers expect, so callers must rely on error callbacks or missing frames to distinguish this case.
- Study notes: this is the simplest portability fallback in the stack-tracing layer.
