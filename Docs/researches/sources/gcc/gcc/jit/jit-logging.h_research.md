# Research: sources/gcc/gcc/jit/jit-logging.h

## Purpose
`jit-logging.h` declares libgccjit’s internal logging primitives: a reference-counted `logger`, the RAII helper `log_scope`, the ownership wrapper `log_user`, and the `JIT_LOG_SCOPE`/`JIT_LOG_FUNC` macros used throughout the subsystem.

## Important APIs/Data Structures
- `class logger` exposes `log`, `log_va`, `enter_scope`, `exit_scope`, and explicit `incref`/`decref` lifetime management.
- `class log_scope` is an inline RAII helper that increments the logger refcount, logs scope entry in the constructor, and logs exit plus decref in the destructor.
- `class log_user` stores `logger *m_logger` and provides convenience wrappers `log`, `enter_scope`, and `exit_scope`.
- Macros:
  - `JIT_LOG_SCOPE(LOGGER)` uses `__PRETTY_FUNCTION__`.
  - `JIT_LOG_FUNC(LOGGER)` uses `__func__`.

## Control Flow
The header makes the fast path cheap: if `m_logger` is `NULL`, `log_user::log`, `enter_scope`, and `exit_scope` all become no-ops. When logging is enabled, `log_scope` ensures the logger stays alive for the whole lexical scope, which matters when destructors themselves emit log messages while object graphs are being torn down.

## Dependencies
- [`jit-common.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-common.h) for `GNU_PRINTF`, `va_list` availability through GCC headers, and namespace consistency.

## Integration Points
- `recording::context`, `playback::context`, `tempdir`, and `result` are documented here as `log_user` subclasses.
- [`jit-logging.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.cc) implements the non-inline methods.
- All major JIT implementation files use the macros defined here for structured trace output.

## Risks
- The macro names instantiate a local variable named `s`; using the macro twice in the same scope without braces would collide.
- Because `logger` uses manual reference counting instead of smart pointers, misuse is possible if callers bypass `log_user`/`log_scope`.
- The header exposes internal logging APIs broadly, so accidental logging inside hot loops can impose significant overhead when enabled.

## Test/Build Signals
- Build-time signal: any consumer that includes this header expects the inline methods and macros to remain stable.
- Runtime signal: null-logger paths should remain side-effect free, while enabled-logger paths should preserve object lifetime during scope logging.
- Traceability signal: the macros are the standard way to instrument JIT internals, so consistency of emitted scope names matters for debugging.
