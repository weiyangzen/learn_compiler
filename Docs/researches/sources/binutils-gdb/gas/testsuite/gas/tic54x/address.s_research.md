# Research: sources/binutils-gdb/gas/testsuite/gas/tic54x/address.s

Source group: `group-000268-4dce90338875`
Grouped report: `Docs/researches/groups/group-000268-4dce90338875_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic54x/address.s`
Purpose: exercises TIC54x addressing-mode syntax permutations.

Important symbols/configuration:
- `_addressing` labels the test block in `.text`.
- Uses `and`/`stl` with direct, indirect, pre/post increment/decrement, bit-reversed/modulo-like suffixes, indexed forms, absolute memory, and symbolic displacement syntax.
- Data symbols `X` and `Y` are declared in `.data` with `.word 0` and `.word 1`.

Dependencies:
- Depends on TIC54x-specific address parser support: `*ar1`, `*ar1-`, `*ar1+`, `*+ar1(X+1)`, `*+ar1(Y)%`, `*(65535)`, and immediate-looking direct symbol operands like `Y`.

Integration role:
- Provides focused parser coverage for the address-expression grammar, separate from opcode semantics.

Risks:
- The file is syntax-heavy and comment-light on exact expected encoding, so a failing case may require backend knowledge to decode.
- It appears aimed at legal forms only; negative parsing cases are not present here.

Study notes:
- The key thing to learn is the TIC54x surface syntax, especially how `*`, `+/-`, `%`, and parenthesized displacements combine.
- `X` and `Y` exist mainly to force symbol-based indexed expressions, not algorithmic behavior.
