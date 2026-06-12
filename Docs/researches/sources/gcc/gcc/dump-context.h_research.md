# Research: sources/gcc/gcc/dump-context.h

## Purpose
`dump-context.h` defines the object-oriented layer behind GCC's `dump_*` APIs. Its main role is to collect dump calls into structured `optinfo` records, route output to immediate dump destinations, and support scoped/nestable optimization reporting, debug dumping, and selftests.

## Important APIs/data structures
- `dump_context`: the central stateful controller. It owns the current scope depth, pending `optinfo`, optional optimization-record writer, and optional selftest pretty-printer sink.
- `dump_pretty_printer`: `pretty_printer` subclass used by `dump_printf*` to preserve semantic dump items instead of flattening everything to plain text.
- `dump_pretty_printer::custom_token_printer`: phase-3 token emitter that converts deferred custom tokens into `optinfo_item` records and coalesces adjacent text chunks.
- `debug_dump_context`: RAII helper that temporarily swaps in a dedicated context targeting `stderr` with all message kinds/priorities enabled.
- `selftest::temp_dump_context`: RAII helper used under `CHECKING_P` to force dump emission and/or optinfo creation in tests.
- Test-facing helpers/macros: `verify_dumped_text`, `verify_item`, `ASSERT_DUMPED_TEXT_EQ`, `ASSERT_IS_TEXT`, `ASSERT_IS_TREE`, `ASSERT_IS_GIMPLE`, `ASSERT_IS_SYMTAB_NODE`.

## Control flow
`dump_context::get()` returns the current singleton context (`s_current`). Typical flow is:

1. A public `dump_*` API in `dumpfile.cc` delegates into the active `dump_context`.
2. `dump_loc` ends any pending `optinfo`, emits location prefixes immediately, and starts a new `optinfo` when optimization records are enabled.
3. Content emitters such as `dump_gimple_stmt`, `dump_generic_expr`, `dump_printf_va`, and `dump_symtab_node` create `optinfo_item`s, emit them to immediate sinks, and optionally append them to the pending `optinfo`.
4. `begin_scope`/`end_scope` maintain `m_scope_depth`, emit explicit scope records, and affect implicit message priority selection.
5. `end_any_optinfo` flushes the pending record to non-immediate destinations such as JSON optimization records.

For formatted output, `dump_pretty_printer` intercepts custom format specifiers and preserves typed entities as items rather than reducing them to plain text too early.

## Dependencies
- `dumpfile.h` for dump flags, metadata/location wrappers, and the public API contract.
- `pretty-print.h` for the printer/token pipeline.
- `optinfo.h` for `optinfo` and `optinfo_item`.
- `selftest.h` for selftest support under `CHECKING_P`.
- Forward declaration of `optrecord_json_writer`, implemented elsewhere and injected into the context.

## Integration points
- Consumed by `dumpfile.cc`, which implements the public dump API on top of this header's classes.
- Supports `-fsave-optimization-record` via `set_json_writer`, `optimization_records_enabled_p`, and JSON writer lifecycle management.
- Provides `debug_dump_context` for ad hoc debugging and `temp_dump_context` for internal selftests.
- The implicit-priority behavior ties dump scopes directly to user-facing versus internals filtering.

## Risks
- The singleton/current-context model is convenient but global-state-heavy; callers must restore contexts correctly when using RAII overrides.
- Pending `optinfo` lifetime is sensitive to scope transitions and stream changes; forgetting to flush would merge logically distinct messages.
- The custom formatter path preserves metadata correctly, but it adds complexity to pretty-print token handling and format-specifier support.
- Selftest-only facilities live in the same interface, so changes must preserve both production and `CHECKING_P` builds.

## Test/build signals
- The header exposes explicit selftest macros and `temp_dump_context`, indicating a built-in verification strategy for dumped text and item structure.
- `CHECKING_P` gates substantial test-only surface area, so successful checking builds are meaningful integration signals.
- No standalone build logic is defined here; correctness is signaled by consumers compiling against the declared interfaces and by dump-related selftests in `dumpfile.cc`.
