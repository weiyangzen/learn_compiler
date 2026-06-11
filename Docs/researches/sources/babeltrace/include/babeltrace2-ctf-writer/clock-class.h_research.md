# Research: sources/babeltrace/include/babeltrace2-ctf-writer/clock-class.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/clock-class.h`
Purpose: public CTF writer API for clock class metadata objects. Important symbols: opaque `struct bt_ctf_clock_class` and getter/setter family for name, description, frequency, precision, offsets, absolute flag, and UUID; `bt_ctf_clock_class_create()` is the constructor. Dependencies: `<stdint.h>` and `babeltrace2-ctf-writer/types.h` for `bt_ctf_bool`. Integration role: clock classes define timestamp semantics used by field types and stream classes in the legacy writer API. Risks/study notes: API is raw-pointer based with integer status returns; lifetime rules are not expressed here, so callers must learn ownership from implementation/docs elsewhere.
