# Research: sources/binutils-gdb/libbacktrace/backtrace.c

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/backtrace.c`
- Implements `backtrace_full`, the main frame-walking API, on top of libgcc unwind interfaces from `unwind.h`.
- Core internal type is `struct backtrace_data`, which carries skip count, library state, callbacks, user data, return code, and a `can_alloc` flag. `unwind()` is the `_Unwind_Backtrace` callback that translates unwind frames into libbacktrace callbacks.
- Key runtime behavior: `backtrace_full` probes memory availability by attempting `backtrace_alloc(state, 4096, NULL, NULL)`. If allocation fails, `unwind()` still traverses frames but calls the user callback with `filename=NULL`, `lineno=0`, `function=NULL` instead of invoking `backtrace_pcinfo`. This is the low-memory fallback referenced by `allocfail.sh`.
- PC normalization is architecture-sensitive: if `_Unwind_GetIPInfo` is available it records whether the IP is before the current instruction; otherwise it uses `_Unwind_GetIP`, and when `ip_before_insn` is false it decrements `pc` to land within the calling instruction range.
- Integration role: depends on allocator hooks from `alloc.c`/other backend, unwind support from GCC runtime, and symbolic resolution via `backtrace_pcinfo`. It is the main bridge from raw unwinding to source-level info.
- Risks/study notes: low-memory mode changes callback semantics substantially; callers must tolerate null filename/function. The unconditional 4096-byte probe is simple but can make behavior allocator-sensitive in tests and may not reflect actual future allocation needs.
