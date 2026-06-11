# Research: sources/babeltrace/include/babeltrace2/trace-ir/stream-class.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/stream-class.h`
- Purpose: Public metadata API for stream classes, defining what stream instances contain and which message/packet/discarded-data features they support.
- Important symbols/configuration: Creation `bt_stream_class_create*()`; containment queries for event classes; identity and metadata setters/getters (`id`, namespace, name, UID, user attributes); structural configuration for default clock class, packet context field class, event common context field class; feature toggles for automatic IDs, packets, discarded events, discarded packets, and associated default clock snapshots; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; directly references trace class, event class, field class, clock class, and value APIs.
- Integration role: Central configuration point that determines downstream object creation rules for streams, packets, events, and message forms. It bridges trace-class metadata to stream/runtime behavior.
- Risks: Many setters require “hot” objects and some freeze passed field classes on success. Packet/discarded support toggles have coupled preconditions with default clocks and packet support. MIP 1-only namespace/UID accessors are explicitly gated. Reusing a field class already attached elsewhere is forbidden.
- Study notes: This header is the policy layer of the trace IR. The most important mental model is that stream-class flags constrain not just metadata but which runtime creation APIs are legal later.
