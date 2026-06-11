# Research: sources/binutils-gdb/gdb/buffered-streams.h

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/buffered-streams.h`
- Purpose: Declares the buffering wrappers and the scope helper for buffered output execution.
- Important symbols/configuration:
  - `buffer_group` owns buffered output records and a `buffered_streams` attachment object.
  - `do_with_buffered_output` is a template wrapper that installs buffering, runs a callback, flushes on success, and preserves the original exception if flush itself throws during error handling.
  - `buffering_file` subclasses `ui_file` and records writes/wraps/flushes into its `buffer_group` while delegating tty/style capabilities to the underlying stream.
  - `buffered_streams` attaches wrappers for `stdout`, `stderr`, `stdlog`, `stdtarg`, and up to two `ui_out` current streams.
- Dependencies:
  - Uses `ui-file.h`, `ui_out`, `std::optional`, and GDB exception handling.
- Integration role:
  - Provides the reusable API surface for any code path that wants output buffering without changing downstream writers.
- Risks:
  - Style escape buffering is stateful via `m_applied_style`; mismatches between buffered and underlying stream style state could be subtle.
  - `do_with_buffered_output` assumes flushing can be deferred safely until the wrapped function completes.
- Study notes:
  - The exception path in `do_with_buffered_output` is the main behavioral nuance: it prefers preserving the original exception over flush errors.
