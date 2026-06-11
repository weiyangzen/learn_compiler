# Research: sources/binutils-gdb/libbacktrace/backtrace.h

Source group: `group-000508-9c2c02494b73`
Grouped report: `Docs/researches/groups/group-000508-9c2c02494b73_research.md`

## `sources/binutils-gdb/libbacktrace/backtrace.h`
- Public C API for libbacktrace. It defines opaque state, callback types, and the external entry points `backtrace_create_state`, `backtrace_full`, `backtrace_simple`, `backtrace_print`, `backtrace_pcinfo`, and `backtrace_syminfo`.
- Important interface contracts: `backtrace_state` is opaque and intentionally never freed; `backtrace_create_state` caches expensive info and is expected to be called once; `threaded` must match actual concurrent usage; `filename` must be permanent if provided.
- Callback semantics are carefully specified. `backtrace_error_callback` can receive `errnum == -1` for semantic absence of debug info or symbol table, distinct from system `errno` failures. `backtrace_full_callback` and `backtrace_syminfo_callback` may receive transient string buffers.
- Portability detail: `uintptr_t` is sourced from glibc `<stdint.h>`, `HAVE_STDINT_H`, or fallback `gstdint.h`. This header is designed to support older systems/toolchains.
- Integration role: everything else in this subset either implements or tests this API. The test programs use both traceback and syminfo paths, and `backtrace-supported.h` augments this API with build-time capability macros.
- Risks/study notes: the no-free-state model is a deliberate lifecycle tradeoff; embedding callers must treat the library as process-lifetime stateful. The comments are part of the contract and explain several non-obvious behaviors that tests rely on.
