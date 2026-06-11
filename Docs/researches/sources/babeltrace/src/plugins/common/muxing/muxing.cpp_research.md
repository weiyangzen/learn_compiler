# Research: sources/babeltrace/src/plugins/common/muxing/muxing.cpp

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/plugins/common/muxing/muxing.cpp`
Implements `muxing::MessageComparator`, which orders Babeltrace messages for multiplexing by trace identity/UUID, trace name, stream-class ID, stream ID, message type priority, and type-specific payload details such as event class, discarded-message counts, and clock snapshots/classes. It depends on the C++ bt2 wrappers, UUID helpers, and message/stream/trace metadata accessors, with MIP-version-sensitive comparisons for trace and clock identity. Risks/notes: in discarded-packets comparison, `_compareOptionals(leftDiscPkts.count(), leftDiscPkts.count(), ...)` compares the left count to itself instead of the right count, so count mismatches are missed; ordering treats present optional values as “smaller” than absent ones.
