# Research: sources/babeltrace/include/babeltrace2/graph/message.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/message.h`
- Purpose: defines the core message ABI for Babeltrace graphs and, via extensive Doxygen, the Message Interchange Protocol (MIP): message kinds, sequencing rules, clock monotonicity, and MIP version negotiation.
- Important symbols: opaque `bt_message`; `bt_message_type` bitflag enum for 8 message kinds; per-kind create/borrow/set APIs; `bt_message_stream_clock_snapshot_state`; refcount helpers `bt_message_get_ref()`, `bt_message_put_ref()`, `BT_MESSAGE_*`; MIP APIs `bt_get_greatest_operative_mip_version*()` and `bt_get_maximal_mip_version()`.
- Dependencies: `babeltrace2/types.h`; cross-references many other ABI types such as `bt_self_message_iterator`, `bt_stream`, `bt_packet`, `bt_event_class`, `bt_clock_snapshot`, `bt_component_descriptor_set`, `bt_integer_range_set_unsigned`, and `bt_logging_level`.
- Integration role: this is the contract that source/filter/sink components and message iterators use to exchange trace IR objects. The header is not just declarations; it is the normative protocol spec for ordering and feature gating by MIP version.
- Risks: API selection is highly state-dependent. Callers must choose the correct constructor based on stream-class packet support, default clock presence, and discarded-event/packet snapshot support. Many functions require “hot” objects before later successful calls freeze them. Message ordering and clock snapshot monotonicity are correctness-critical.
- Study notes: the regular-expression summaries near the end are the clearest concise model of valid per-stream sequences. There are visible documentation copy/paste hazards in some discarded-events preconditions referring to discarded packets properties; treat those spots cautiously and confirm against implementation if behavior matters.
