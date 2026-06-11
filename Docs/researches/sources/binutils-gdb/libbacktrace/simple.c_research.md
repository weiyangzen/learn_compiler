# Research: sources/binutils-gdb/libbacktrace/simple.c

Source group: `group-000511-65c1c80f9515`
Grouped report: `Docs/researches/groups/group-000511-65c1c80f9515_research.md`

## `sources/binutils-gdb/libbacktrace/simple.c`
- Purpose: implementation of `backtrace_simple` using the unwind library.
- Important symbols: `struct backtrace_simple_data`, `simple_unwind`, `backtrace_simple`.
- Key behavior: walks frames with `_Unwind_Backtrace`, skips requested frames plus itself, normalizes PC by subtracting 1 when the IP is after the call instruction, and stops early if the user callback returns nonzero.
- Dependencies: `unwind.h`, `_Unwind_GetIP` / `_Unwind_GetIPInfo`, public callback types.
- Integration role: lightweight stack-walk path that collects PCs only, leaving symbol/fileline resolution to callers.
- Risks: relies on unwind semantics and instruction-pointer adjustment conventions; `state` and `error_callback` are stored in the struct but unused here.
- Study notes: compare with `nounwind.c` to see the feature-disabled alternative.
