# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-meanings.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-update-meanings.cpp`
Assigns semantic meanings to well-known header/context fields by name, such as `magic`, `stream_id`, `timestamp_begin`, `packet_size`, and event header `id`. The helper `set_int_field_class_meaning_by_name()` recursively tags integer-like fields, while stream-level logic also clears `timestamp_end`’s `mapped_clock_class` to prevent immediate clock updates during decoding. Integration role is semantic annotation for downstream IR/decoder behavior; risk is that the mapping is name-based and therefore only applies to canonical field names present in untranslated legacy classes.
