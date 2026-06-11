# Research: sources/babeltrace/include/babeltrace2/graph/self-message-iterator.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/self-message-iterator.h`
- Purpose: private API for message iterator methods.
- Important symbols: opaque `bt_self_message_iterator` and configuration type; `bt_self_message_iterator_borrow_component()`; `bt_self_message_iterator_borrow_port()`; iterator user-data setters/getters; `bt_self_message_iterator_is_interrupted()`; `bt_self_message_iterator_configuration_set_can_seek_forward()`; `bt_self_message_iterator_get_graph_mip_version()`.
- Dependencies: `babeltrace2/types.h`.
- Integration role: provides the runtime context from which message iterators emit messages, expose seekability, store iterator-local state, and adapt to graph interruption/MIP constraints.
- Risks: `set_can_seek_forward()` is only valid during iterator initialization, and the docs tie correctness to all messages carrying clock snapshots. Long-running iterators need to poll interruption explicitly. User data is raw `void *`.
- Study notes: message creation itself is not here; it is in `graph/message.h`, which requires a `bt_self_message_iterator *` and therefore makes this header part of the message-production path.
