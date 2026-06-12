# Research: sources/gcc/gcc/diagnostics/diagnostic-info.h

## Purpose
Declares the payload structure representing a single diagnostic before sinks render it.

## Important APIs/Data Structures
`diagnostics::diagnostic_info` bundles `text_info m_message`, `rich_location *m_richloc`, optional `metadata`, client-owned auxiliary pointer `m_x_data`, severity `m_kind`, controlling `option_id`, and nested `inlining_info`. `inlining_info` stores the inlining stack locations, an abstract-origin pointer, and a flag indicating whether all relevant locations are in system headers.

## Control Flow
`context.cc` initializes this struct in `diagnostic_set_info`/`diagnostic_set_info_translated`, populates inlining info before enablement checks, and then passes the instance through severity adjustment, sink formatting, and post-output handling.

## Dependencies
Relies on `text_info`, `rich_location`, `metadata`, `kind`, `option_id`, `location_t`, and `auto_vec`, all provided elsewhere in GCC diagnostics/core headers.

## Integration Points
This struct is the common currency between frontend emission helpers, `diagnostics::context`, and sinks. Any sink implementation that reports or serializes diagnostics consumes data from this layout.

## Risks
The structure mixes owned and borrowed fields without explicit lifetime annotations in the type system. `m_x_data` is client-defined, so misuse there can create formatting-time type hazards. `m_iinfo` is mutable contextual data filled in by the context rather than by the caller.

## Test/Build Signals
No direct tests here, but nearly every diagnostics code path constructs or inspects `diagnostic_info`, so layout or semantic changes would have wide blast radius.
