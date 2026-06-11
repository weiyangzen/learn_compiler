# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/parse-wasm-2.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/parse-wasm-2.s`
Purpose: hand-encoded small wasm module fixture. Key symbols/config: raw header, type section, function section, and code section with LEB128-encoded lengths and a body that appears to return constant `42`. Integration: tests wasm parser traversal beyond the header-only case. Risks/study: every byte is positional; changes must preserve exact LEB128 structure.
