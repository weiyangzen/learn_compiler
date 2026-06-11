# Research: sources/binutils-gdb/gas/testsuite/gas/wasm32/allinsn.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/wasm32/allinsn.s`
Purpose: broad WebAssembly text-assembly opcode coverage. Important symbols/configuration: no labels except `signature FvildffdliE`; covers control flow, memory ops with `a=0` alignment syntax, numeric conversions, reinterpretations, constants, and block signatures like `block[]`, `if[i]`, `loop[l]`. Dependencies/integration: validates GAS wasm32 parser for the textual instruction dialect and immediate arity rules. Risks/study: no module scaffolding or expected diagnostics; excellent opcode surface survey.
