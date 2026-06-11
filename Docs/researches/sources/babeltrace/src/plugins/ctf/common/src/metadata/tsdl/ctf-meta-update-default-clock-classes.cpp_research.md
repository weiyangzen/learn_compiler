# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-default-clock-classes.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-default-clock-classes.cpp`
Finds mapped clock classes inside stream-related field classes and establishes each stream class’s `default_clock_class` when exactly one mapped clock is present. `find_mapped_clock_class()` recursively scans ints/enums and compound containers, while `update_stream_class_default_clock_class()` merges findings across packet context, event header/common context, and all event classes. Main risk is ambiguity: multiple distinct mapped clock classes in a stream are treated as errors, and any mapped clock found in the trace packet header is also rejected.
