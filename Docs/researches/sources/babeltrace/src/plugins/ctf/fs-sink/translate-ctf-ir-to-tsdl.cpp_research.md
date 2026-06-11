# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.cpp`
- Purpose: renders the internal CTF IR into TSDL text for CTF 1.8 metadata.
- Important symbols: formatting helpers (`append_indent`, `append_uuid`, `append_integer_field_class_from_props`), recursive field emitters (`append_field_class`, `append_struct_field_class_members`, `append_option_field_class`, `append_variant_field_class`), class emitters (`append_event_class`, `append_stream_class`), and `translate_trace_ctf_ir_to_tsdl()`.
- Dependencies: GLib strings, Babeltrace C APIs for IR details, endian macros, and the internal CTF IR model.
- Integration role: selected by `fs_sink_trace_destroy()` when `ctf_version == 1`; it consumes translation decisions like generated length/tag refs and protected identifiers.
- Risks: it only supports the subset already normalized into the internal model; unsupported types are expected to have been translated away earlier. Option fields are downgraded into generated enum+variant constructs, so round-tripping is representational rather than exact.
- Study notes: many comments explain legacy-CTF compromises: booleans become 8-bit integers, bit arrays become hex integers, and generated selector/length fields are emitted immediately before dependent members when needed.
