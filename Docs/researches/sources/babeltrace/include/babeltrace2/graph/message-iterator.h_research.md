# Research: sources/babeltrace/include/babeltrace2/graph/message-iterator.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/message-iterator.h`

- Purpose: runtime API for creating and operating message iterators, which are the actual transport mechanism for trace messages between components.
- Important symbols/configuration:
  - Opaque type: `bt_message_iterator`.
  - Creation:
    - `bt_message_iterator_create_from_message_iterator()` for filter-side chaining.
    - `bt_message_iterator_create_from_sink_component()` for sink-side consumption.
  - Component access: `bt_message_iterator_borrow_component()`.
  - Main operation: `bt_message_iterator_next()` returning a library-managed batch array and owned message references.
  - Seek capability/query operations:
    - `bt_message_iterator_can_seek_beginning()`
    - `bt_message_iterator_seek_beginning()`
    - `bt_message_iterator_can_seek_ns_from_origin()`
    - `bt_message_iterator_seek_ns_from_origin()`
  - Configuration query: `bt_message_iterator_can_seek_forward()`.
  - Lifetime helpers: `bt_message_iterator_get_ref()`, `bt_message_iterator_put_ref()`, `BT_MESSAGE_ITERATOR_PUT_REF_AND_RESET`, `BT_MESSAGE_ITERATOR_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Uses self-component/self-port types, message array typedefs, and status macros defined elsewhere.
- Integration role:
  - Consumes the class-level contracts from `message-iterator-class.h` and exposes them as concrete runtime operations for sinks and upstream filter iterators.
  - Forms the operational layer beneath graph execution: sink consume methods and filter iterator implementations both use this API.
- Risks:
  - `next()` transfers message ownership to the caller through the returned array; callers must release or move refs before the next iterator operation or destruction.
  - The returned message pointer array is library-managed and only stable until the next operation on that iterator.
  - After failed/non-OK seek operations, `next()` is invalid until another seek succeeds; callers must respect the state machine.
  - Creation requires connected input ports; constructing iterators too early in graph lifecycle is invalid.
- Study notes:
  - The header distinguishes two creation contexts clearly: sink methods versus iterator methods.
  - Seeking is intentionally two-step (`can_seek_*` then `seek_*`) with “no other operation in between” semantics, matching the guarantees described in the class header.
  - `can_seek_forward()` is a property query, not a seek operation; it exposes configuration derived during iterator initialization.
