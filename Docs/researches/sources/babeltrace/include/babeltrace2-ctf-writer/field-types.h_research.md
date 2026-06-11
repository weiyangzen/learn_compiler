# Research: sources/babeltrace/include/babeltrace2-ctf-writer/field-types.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2-ctf-writer/field-types.h`
Purpose: core legacy schema/type API for CTF writer fields. Important symbols: enums for scope, field type IDs, byte order, string encoding, integer base; constructors and accessors for integer, floating point, enumeration, string, structure, array, sequence, and variant types; compatibility helpers like `bt_ctf_field_type_integer_get_signed()`. Dependencies: `<stdint.h>`, `<stddef.h>`, `types.h`, and opaque links to clocks and fields. Integration role: defines the type system that underpins traces, stream classes, event classes, and field instances. Risks/study notes: this header is ABI-significant because enum values and function names define the public schema model; variant/sequence APIs suggest tag/length name coupling that callers must keep consistent manually.
