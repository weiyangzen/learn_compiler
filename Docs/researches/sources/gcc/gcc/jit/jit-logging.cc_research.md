# Research: sources/gcc/gcc/jit/jit-logging.cc

## Purpose
`jit-logging.cc` implements the internal logging backend used by libgccjit contexts, results, tempdirs, and replay objects. It provides a reference-counted logger, indentation-aware scope tracing, and the `log_user` ownership wrapper that lets multiple JIT objects share one logger safely.

## Important APIs/Data Structures
- `logger::logger(FILE *f_out, int flags, int verbosity)` starts the stream by writing the GCC version banner via `print_version`.
- `logger` fields:
  - `m_refcount`
  - `m_f_out`
  - `m_indent_level`
  - `m_log_refcount_changes`
- Core methods: `incref`, `decref`, `log`, `log_va`, `enter_scope`, `exit_scope`.
- `log_user` wraps a `logger *` and centralizes reference-count adjustments in its constructor, destructor, and `set_logger`.

## Control Flow
Logger lifetime is explicit. Objects that own or borrow a logger call `incref`, and `decref` deletes the logger when the count reaches zero. `logger::log()` forwards varargs into `log_va()`, which prints a `JIT:` prefix, indentation spaces, the formatted message, a newline, and immediately flushes the stream so crash-time logs are not lost in buffers.

Scope nesting is represented by `enter_scope()` and `exit_scope()`. Enter logs `entering: <scope>` and increments indentation; exit decrements indentation if possible and logs `exiting: <scope>`, flagging mismatched indentation if the counter is already zero. `log_user::set_logger()` safely swaps logger ownership by incrementing the new logger before decrementing the old one.

## Dependencies
- GCC core headers and `toplev.h` for `print_version`.
- Declarations from [`jit-logging.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.h).
- Standard `FILE*`/`fprintf`/`fflush` facilities through GCC’s `system.h`.

## Integration Points
- [`jit-logging.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-logging.h) exposes the RAII-facing API and macros; this file supplies behavior.
- [`jit-playback.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/jit-playback.cc) and [`dummy-frontend.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/jit/dummy-frontend.cc) make heavy use of `JIT_LOG_SCOPE` to trace replay and diagnostic activity.
- Any `log_user` subclass inherits the reference-count discipline implemented here.

## Risks
- `logger` deletes itself from `decref`, so callers must never access the pointer after a decrement that could reach zero.
- Logging is flush-on-every-line, which is good for diagnostics but can be expensive under very verbose traces.
- `m_log_refcount_changes` is hardcoded false here, so refcount debugging requires code changes rather than a runtime toggle.

## Test/Build Signals
- Build-time signal: this file must stay compatible with GCC’s internal version-printing and diagnostics infrastructure.
- Runtime signal: properly nested `JIT_LOG_SCOPE` usage should produce indented enter/exit traces without mismatched indentation warnings.
- Lifetime signal: no use-after-free should occur when contexts/results/temporary objects hand loggers around through `log_user`.
