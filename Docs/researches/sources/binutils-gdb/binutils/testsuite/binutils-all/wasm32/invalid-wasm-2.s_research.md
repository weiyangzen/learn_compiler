# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/invalid-wasm-2.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/invalid-wasm-2.s`
Purpose: second malformed wasm fixture. Key symbols/config: lowercase `"asm"` magic is correct, but version bytes encode `2`. Integration: tests parser rejection/reporting for unsupported or invalid version. Risks/study: contrasts with the magic-error case above.
