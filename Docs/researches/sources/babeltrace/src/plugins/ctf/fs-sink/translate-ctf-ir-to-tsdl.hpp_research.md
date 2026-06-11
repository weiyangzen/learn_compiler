# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.hpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-tsdl.hpp`
- Purpose: declares the CTF-IR-to-TSDL metadata translator entry point.
- Important symbols: `translate_trace_ctf_ir_to_tsdl(struct fs_sink_ctf_trace *trace, GString *tsdl)`.
- Dependencies: GLib `GString`; forward dependence on `fs_sink_ctf_trace`.
- Integration role: called during trace destruction for CTF 1.8 output.
- Risks: same interface caveat as the JSON header: relies on the including translation unit to already know or tolerate the incomplete `fs_sink_ctf_trace` type.
- Study notes: intentionally tiny surface area.
