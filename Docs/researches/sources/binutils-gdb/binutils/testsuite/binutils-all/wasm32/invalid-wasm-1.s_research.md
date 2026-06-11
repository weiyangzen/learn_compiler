# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/invalid-wasm-1.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/wasm32/invalid-wasm-1.s`
Purpose: malformed wasm binary fixture. Key symbols/config: raw `.data` bytes start with `0`, uppercase `"ASM"`, and version `1`. Integration: tests parser rejection/reporting for bad magic. Risks/study: raw bytes bypass any assembler-side validation.
