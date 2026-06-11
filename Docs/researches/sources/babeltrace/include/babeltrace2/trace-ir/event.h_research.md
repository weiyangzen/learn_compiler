# Research: sources/babeltrace/include/babeltrace2/trace-ir/event.h

Source group: `group-000004-289344b2018c`
Grouped report: `Docs/researches/groups/group-000004-289344b2018c_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/event.h`

Purpose: public trace-IR data API for inspecting concrete event instances carried by event messages: class, conceptual container stream/packet, and attached payload/context fields.

Important symbols/configuration:
- Opaque type: `bt_event`.
- Relationship accessors:
  - `bt_event_borrow_class(_const)`.
  - `bt_event_borrow_stream(_const)`.
  - `bt_event_borrow_packet(_const)` when the stream class supports packets.
- Field accessors:
  - `bt_event_borrow_payload_field(_const)`.
  - `bt_event_borrow_specific_context_field(_const)`.
  - `bt_event_borrow_common_context_field(_const)`.

Dependencies:
- Depends on `types.h` for opaque event-class, stream, packet, and field types.
- Semantics depend on `event-class.h` and stream-class APIs that define whether those fields exist and what their classes are.

Integration role:
- This is the runtime data-view counterpart to `event-class.h`.
- Events are not created directly; they are obtained from event messages, so this header is part of the message-to-trace-IR inspection boundary.

Risks:
- All access is borrowed; lifetime is tied to the owning event/message.
- Packet access has a documented precondition based on stream-class packet support; misuse is a caller error.
- Any of payload/specific/common context fields may be absent if the corresponding class-level schema is not defined.

Study notes:
- The event object is intentionally thin: all schema comes from its event class or stream class, and all lifetime/creation flows through message APIs.
- The absence of setters here reinforces that events are typically populated during controlled message construction, then inspected downstream.
