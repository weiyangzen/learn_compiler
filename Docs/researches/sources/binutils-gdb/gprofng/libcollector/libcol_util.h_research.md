# Research: sources/binutils-gdb/gprofng/libcollector/libcol_util.h

Source group: `group-000461-13243264c652`
Grouped report: `Docs/researches/groups/group-000461-13243264c652_research.md`

## `sources/binutils-gdb/gprofng/libcollector/libcol_util.h`
- Purpose: public/internal header for the collector utility layer, declaring helper APIs, thread/mutex abstractions, dynamic-function load hooks, signal/timer helpers, and architecture-specific atomic/register-access primitives.
- Important symbols/configuration:
  - Declares `__collector_util_init()`, `__collector_libkstat_funcs_init()`, `__collector_libscf_funcs_init()`.
  - Exposes internal libc-replacement helpers (`__collector_memcpy`, string helpers, allocators, XML snprintf variants).
  - Defines collector thread identity macros on top of `__collector_gettid()`: `__collector_lwp_self()` and `__collector_thr_self()`.
  - Defines `collector_mutex_t` as `volatile int` with `COLLECTOR_MUTEX_INITIALIZER` and `__collector_mutex_init(...)`.
  - Declares dynamic code registration APIs `__collector_int_func_load` / `__collector_int_func_unload`.
  - Provides arch-specific inline atomics and register accessors:
    - Intel: `__collector_inc_32`, `__collector_dec_32`, `__collector_subget_32`, `__collector_getsp`, `__collector_getfp`, `__collector_getpc`, CAS helpers.
    - AArch64/RISCV: GCC `__sync_*` builtins.
    - Other arch path: extern declarations, notably for SPARC-style implementations.
- Dependencies:
  - `stdarg.h`, `pthread.h`, `signal.h`, and architecture/config macros expected from surrounding build headers.
- Integration role:
  - Shared ABI surface for collector internals; many modules can use these helpers without directly depending on libc semantics.
  - Inline atomics/register helpers are performance-sensitive building blocks for sampling, unwinding, and lockless state updates.
- Risks:
  - Declares `__collector_strncat` but no visible implementation in the provided C file.
  - Contains duplicate `__collector_strchr` declaration.
  - Inline assembly interfaces are architecture- and ABI-sensitive; misuse or compiler constraint drift would be hard to debug.
- Study notes:
  - This header is not just declarations; for several architectures it is the actual implementation site for atomic primitives and stack/frame/program-counter capture.
