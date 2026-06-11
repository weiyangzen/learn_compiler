# Research: sources/babeltrace/include/babeltrace2/graph/message-iterator-class.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/message-iterator-class.h`

- Purpose: developer-facing API for defining message iterator classes used by source and filter component classes. This is the ABI contract for iterator behavior.
- Important symbols/configuration:
  - Opaque type: `bt_message_iterator_class`.
  - Mandatory method type: `bt_message_iterator_class_next_method`; required at `bt_message_iterator_class_create()`.
  - Optional method types:
    - `bt_message_iterator_class_initialize_method`
    - `bt_message_iterator_class_finalize_method`
    - `bt_message_iterator_class_seek_beginning_method`
    - `bt_message_iterator_class_can_seek_beginning_method`
    - `bt_message_iterator_class_seek_ns_from_origin_method`
    - `bt_message_iterator_class_can_seek_ns_from_origin_method`
  - Setters: `bt_message_iterator_class_set_initialize_method()`, `_set_finalize_method()`, `_set_seek_beginning_methods()`, `_set_seek_ns_from_origin_methods()`.
  - Lifetime helpers: `bt_message_iterator_class_get_ref()`, `bt_message_iterator_class_put_ref()`, `BT_MESSAGE_ITERATOR_CLASS_PUT_REF_AND_RESET`, `BT_MESSAGE_ITERATOR_CLASS_MOVE_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Relies heavily on opaque self-types and status-code macros coming from the broader Babeltrace type system.
  - “Hot” precondition on setter APIs means setters are only valid before freezing.
- Integration role:
  - This is how component-class authors provide iterator behavior consumed later by `message-iterator.h` creation and operation APIs.
  - It defines sequencing, seeking, interruption, and initialization/finalization hooks for runtime iterators.
- Risks:
  - The method contracts are strict: `next` must emit at least one message on `OK`, preserve sequence rules, and ensure event fields are set.
  - Seek methods have call-order guarantees tied to corresponding `can_seek_*` methods; implementations that depend on extra hidden state transitions may break contract.
  - Optional `can_seek_*` methods default semantically to “always true” if omitted while seek methods exist; that can overstate capabilities if authors are careless.
  - The macro name `BT_MESSAGE_ITERATOR_CLASS_MOVE_MOVE_REF` looks like a naming typo and is ABI-visible in headers; downstream code must use the published spelling.
- Study notes:
  - The extensive prose here is effectively a behavioral spec for plugin authors.
  - `initialize` can set “can seek forward” through the iterator configuration object, enabling fallback time-seek behavior even without a dedicated seek-ns method.
