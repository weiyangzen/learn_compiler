# Research: sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.cpp

Source group: `group-000033-385d88550f3e`
Grouped report: `Docs/researches/groups/group-000033-385d88550f3e_research.md`

## `sources/babeltrace/src/plugins/ctf/fs-sink/translate-ctf-ir-to-json.cpp`
- Purpose: emits CTF 2 metadata stream fragments as JSON text from the internal `fs_sink_ctf_*` model plus source trace IR annotations.
- Important symbols: `jsonFromIrValue()`, `jsonClkClsFromIr()`, `jsonFcFromFs()`, `jsonStructFcMemberClassesFromFs()`, `jsonOptFcFromFs()`, `jsonVarFcFromFs()`, `jsonDataStreamClsFromFs()`, `jsonTraceClsFromFs()`, `appendFragment()`, `translate_trace_ctf_ir_to_json()`.
- Dependencies: `nlohmann::json`, Babeltrace C++ wrappers (`bt2::*`), JSON key constants from `../common/metadata/json-strings.hpp`, endian macros, UUID helpers, and the internal CTF IR model.
- Integration role: selected by `fs_sink_trace_destroy()` when `ctf_version == 2`; it serializes both translated layout decisions and preserved IR metadata such as identities, user attributes, environment, log level, and EMF URI.
- Risks: this code synthesizes hidden selector/length members for CTF-2 representations of “generated before” constructs, using UUID-derived names; consumers must honor those generated keys via field locations. It also assumes `mediaType()` is present for blobs and dereferences it directly.
- Study notes: the emitted metadata is record-separated with ASCII `0x1e`, not a single JSON document. Generated helper members are marked with `bt` namespaced attributes like `"is-key-only": true`.
