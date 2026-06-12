# Research: sources/gcc/gcc/opt-problem.h

## Purpose
Defines lightweight wrapper types for returning success/failure values while optionally attaching a rich missed-optimization explanation through a global `opt_problem` singleton.

## Important APIs/data structures
- `class opt_problem`: owns an `optinfo`, exposes `get_dump_location`, `get_optinfo`, and `emit_and_clear`.
- Template base `opt_wrapper<T>`: stores only the wrapped value and presents access to the current singleton problem.
- `opt_result`: boolean success/failure wrapper with `success`, `failure_at`, and `propagate_failure`.
- `opt_pointer_wrapper<PtrType_t>` and typedef `opt_tree`: pointer-return analogs that treat `NULL` as failure.

## Control flow
The design makes wrappers look as if they carry an `opt_problem*`, but the pointer is actually global. `failure_at` creates an `opt_problem` only when `dump_enabled_p()` is true; otherwise the wrapper degenerates to a plain bool or pointer. Callers propagate failures by returning wrappers directly or via `propagate_failure`, and a higher-level site can later fetch the singleton and emit it.

## Dependencies
- `diagnostic-core.h` for dump-format attributes.
- `optinfo.h` for stored optimization diagnostics.
- `tree` is required indirectly for `opt_tree`.

## Integration points
This header offers a reusable convention for optimization passes that want accurate failure provenance without bloating normal return types. It is especially suitable for vectorizer-style validation pipelines that have many early exits.

## Risks
- Global singleton semantics mean only one outstanding problem is tracked at a time.
- Implicit conversion back to the wrapped type is convenient but can hide misuse if callers forget to propagate failures explicitly.
- The abstraction depends on callers understanding that diagnostics may disappear entirely when dumping is off.

## Test/build signals
The API is validated by `opt-problem.cc` selftests. At build time, most mistakes show up as type mismatches or misuse of dump-format attributes. Runtime usefulness appears in optimization dump quality rather than generated code changes.
