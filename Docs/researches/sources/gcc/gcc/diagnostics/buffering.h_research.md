# Research: sources/gcc/gcc/diagnostics/buffering.h

## Purpose
`diagnostics/buffering.h` declares the diagnostics buffering abstraction: a context-owned logical buffer for queued diagnostics and an abstract per-sink buffer interface implemented by individual output sink types.

## Important APIs/data structures
- `class buffer`
  - constructor/destructor
  - `dump`
  - `diagnostic_count`
  - `empty_p`
  - `move_to`
  - private `ensure_per_sink_buffers`
  - private state: owning `context &`, optional `auto_vec<per_sink_buffer *> *`, and `counters`
- `class per_sink_buffer`
  - pure virtual `dump`
  - pure virtual `empty_p`
  - pure virtual `move_to`
  - pure virtual `clear`
  - pure virtual `flush`
- Forward declarations for `sink` and `text_sink`

## Control flow
- The header defines the conceptual flow rather than code:
  - a `diagnostics::context` can direct emitted diagnostics into a `buffer`,
  - the buffer stores sink-specific buffered payloads through `per_sink_buffer` polymorphism,
  - later the buffer can be flushed, moved, or cleared.
- The comments explicitly constrain usage: buffering cannot be reconfigured inside a diagnostic group, and non-empty buffers imply sink configuration must remain stable.

## Dependencies
- Includes `diagnostics/counters.h`.
- Depends on the existence of `diagnostics::context` and sink subclasses, but forward-declares most of that interface to keep the header light.

## Integration points
- `buffer` is declared as a friend of `context`, making the buffering API intentionally context-driven.
- Every diagnostics sink type is expected to provide a concrete `per_sink_buffer` implementation so buffering works across multiple output formats, not just text.

## Risks
- The abstraction requires all sinks to implement buffering correctly and compatibly; one weak sink implementation can break the whole feature.
- `buffer` owns raw `per_sink_buffer *` values, so correct destruction and move semantics depend on disciplined implementation.
- Because a buffer stores format-specific representations, changing sink sets after buffering has started is explicitly unsupported.

## Test/build signals
- The virtual interface and `dump` hooks indicate debugging and inspection are expected usage modes during development.
- No tests live in the header; build signal is successful implementation by sinks and correct linkage with `buffering.cc`.
