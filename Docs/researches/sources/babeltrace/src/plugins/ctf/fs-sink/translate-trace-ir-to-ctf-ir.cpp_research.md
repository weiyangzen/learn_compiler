# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-trace-ir-to-ctf-ir.cpp`
- Purpose: performs the core schema translation from Babeltrace trace IR field classes/paths into the sink’s simplified/internal CTF IR, including CTF 1.8 compatibility workarounds and reference-generation logic.
- Important symbols: `TraceIrToCtfIrCtx`; identifier helpers `ist_valid_identifier()` and `must_protect_identifier()`; field-path resolution helpers `create_relative_field_ref()`, `create_absolute_field_ref()`, `resolve_field_class()`; recursive translators `translate_*_field_class()`; ref-fixup pass `set_field_refs()`; object translators `translate_event_class()`, `translate_stream_class()`, `translate_trace_trace_ir_to_ctf_ir()`, and the `try_translate_*` lookup wrappers.
- Dependencies: GLib arrays/strings, Babeltrace field-class and field-path APIs, `bt2` wrappers for a few C++ conveniences, sink configuration (`ctf_version`, LTTng index mode), and the internal CTF IR constructors.
- Integration role: this is the normalization layer every writer depends on. It decides how unsupported IR concepts are represented in output metadata/data for both CTF 1.8 and CTF 2.
- Risks: it contains several format-sensitive fallbacks where failure changes emitted schema shape, especially around dynamic lengths, options, variants, and protected TSDL names. Visible bug: when setting `default_clock_class_name`, a prepended `_` for protected TSDL names is immediately overwritten by `g_string_assign(..., name)`, so name protection does not actually stick. Another important risk is that environment validation for `translate_trace_trace_ir_to_ctf_ir()` only allows signed integers and strings, which is stricter than the JSON emitter later supports.
- Study notes: the CTF 1.8 path-resolution logic strongly prefers short relative references because some readers do not support deep relative paths. The Trace Compass `cpu_id` packet-context workaround is explicitly encoded here and only activated when LTTng index creation is enabled.
