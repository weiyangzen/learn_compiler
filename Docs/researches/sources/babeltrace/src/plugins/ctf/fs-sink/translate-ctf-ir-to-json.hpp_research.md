# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.hpp`
- Purpose: declares the CTF-IR-to-JSON metadata translator entry point.
- Important symbols: `translate_trace_ctf_ir_to_json(struct fs_sink_ctf_trace *trace, GString *json)`.
- Dependencies: GLib `GString`; forward dependence on `fs_sink_ctf_trace`.
- Integration role: used only from trace finalization to build the metadata stream contents for CTF 2 output.
- Risks: the header does not include the `fs_sink_ctf_trace` definition, so callers depend on external include ordering or prior forward declarations.
- Study notes: minimal interface; the implementation does all heavy lifting.
