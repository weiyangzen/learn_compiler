# Research: sources/babeltrace/src/ctf-writer/validation.c

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/ctf-writer/validation.c`
- Purpose: resolves and validates trace/stream/event field types, creating frozen copies when recursive resolution could mutate sequence/variant-bearing types.
- Important symbols: `validate_trace_types()`, `validate_stream_class_types()`, `validate_event_class_types()`, `field_type_contains_sequence_or_variant_ft()`, `bt_ctf_validate_class_types()`, `bt_ctf_validation_replace_types()`, `bt_ctf_validation_output_put_types()`.
- Dependencies: resolve engine `bt_ctf_resolve_types()`, field-type validation/introspection, object refcount helpers, trace/stream/event common structs, values/environment.
- Integration role: this is the main field-type normalization layer used by trace assembly; it decouples “validate and maybe mutate copies” from “commit validated types back into owning classes”.
- Risks: ownership flow is subtle because original refs are acquired, maybe replaced with copies, then moved into output; error paths must release all partially created copies; duplicate `#include "field-types.h"` is harmless but noisy.
- Study notes: the copy-on-sequence/variant rule is the key design point; plain field-type trees can be validated in place, but resolvable types are copied and frozen before use.
