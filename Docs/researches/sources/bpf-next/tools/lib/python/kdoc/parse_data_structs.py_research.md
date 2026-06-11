# Research: sources/bpf-next/tools/lib/python/kdoc/parse_data_structs.py

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/parse_data_structs.py`
Purpose: scans C headers/sources and emits ReStructuredText with cross-references for defines, ioctls, typedefs, enums, structs, and enum members. Important symbols: `ParseDataStructs`, rule stores (`ignore`, `replace`, `namespace`), `DEF_SYMBOL_TYPES`, parsers `RE_ENUMS`/`RE_STRUCTS`, and output paths `gen_output()` / `gen_toc()`. Dependencies/integration: standalone regex parser plus optional exceptions file; designed for documentation generation that links uAPI declarations back into Sphinx C-domain or `:ref:` targets. Risks/study notes: `apply_exceptions()` uses `name` in error paths without defining it in scope, and line-continuation handling appends only `line[-1]` for backslash-continued lines, which looks like a real bug; matching is intentionally shallow, so macros/typedef forms outside its narrow regex set will be missed.
