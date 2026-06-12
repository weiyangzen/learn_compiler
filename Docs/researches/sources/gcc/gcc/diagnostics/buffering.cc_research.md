# Research: sources/gcc/gcc/diagnostics/buffering.cc

## Purpose
`diagnostics/buffering.cc` implements buffered diagnostic emission for `diagnostics::context`. It lets diagnostics be accumulated per sink, then either flushed to output, cleared, or moved into another buffer.

## Important APIs/data structures
- `diagnostics::context` methods:
  - `set_diagnostic_buffer`
  - `clear_diagnostic_buffer`
  - `flush_diagnostic_buffer`
- `diagnostics::buffer` methods:
  - constructor/destructor
  - `dump`
  - `empty_p`
  - `move_to`
  - `ensure_per_sink_buffers`
- Supporting state:
  - `buffer::m_per_sink_buffers`
  - `buffer::m_diagnostic_counters`
  - context fields `m_sinks`, `m_diagnostic_buffer`, `m_last_location`, and diagnostic-group nesting counters

## Control flow
- `context::set_diagnostic_buffer` either activates a borrowed `buffer` across all sinks or disables buffering by clearing sink buffers.
- Before switching, it rejects no-op self-assignment and asserts that no diagnostic group or nesting level is active, simplifying sink behavior.
- When enabling buffering, it lazily asks the buffer to create a sink-specific buffer for each output sink and installs them into the sinks.
- `clear_diagnostic_buffer` clears each per-sink buffer, resets buffered counters, and resets `m_last_location` so later real output does not suppress caret lines incorrectly.
- `flush_diagnostic_buffer` flushes all per-sink buffers, merges buffered counters into the live context, then runs normal post-output actions such as `action_after_output` and `check_max_errors`.
- `buffer::move_to` either transfers ownership of the entire per-sink vector to an empty destination or performs sink-by-sink move operations into an already initialized destination buffer.
- `ensure_per_sink_buffers` is intentionally lazy because once buffers exist, the sink set is assumed stable.

## Dependencies
- Includes `diagnostics/buffering.h`, `diagnostics/sink.h`, and `diagnostics/dumping.h`.
- Depends on `diagnostics::context` internals and sink interfaces, including per-sink buffer construction via `sink_->make_per_sink_buffer()`.
- Uses GCC containers such as `auto_vec`.

## Integration points
- This file is the implementation for the buffer abstractions declared in `diagnostics/buffering.h`.
- It integrates directly with the diagnostics sink layer; each sink is responsible for creating a buffer subtype that knows how to retain its own output representation.
- Post-flush processing hands control back to the normal context error-limit machinery, so buffered diagnostics still affect global counts and fatality policies.

## Risks
- Buffering is constrained by design: changing buffering during a diagnostic group or nested diagnostic context is forbidden, and changing sink topology after buffers exist is unsupported.
- `buffer::empty_p` returns based on the first per-sink buffer encountered, so it assumes all sink buffers stay in lockstep emptiness.
- The buffer object borrows the context and installs per-sink buffers into sinks, so lifetime ordering between context, sinks, and buffers matters.
- Error accounting is deferred until flush; callers must not assume buffered diagnostics have already affected limit checks.

## Test/build signals
- Assertions enforce the intended usage model around grouping, nesting, and sink-count consistency.
- `dump` support indicates diagnostics buffering is expected to be introspectable in debugging builds.
- No standalone tests appear here; behavioral validation comes from sink output, buffer moves/flushes, and max-error handling after flush.
