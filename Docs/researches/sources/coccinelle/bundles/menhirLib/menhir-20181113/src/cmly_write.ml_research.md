# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_write.ml

## Purpose
This module serializes Menhir’s current grammar and automaton into the `.cmly` interchange format.

## Important APIs/Data Structures
- `write : string -> unit` is the public entry point.
- Local encoders convert source structures into `Cmly_format` records: `terminal`, `nonterminal`, `symbol`, `action`, `rhs`, `production`, `lr0_state`, `lr1_state`, and `encode`.
- It serializes a `grammar` value preceded by a versioned magic string.

## Control Flow
`encode` queries `Front.grammar`, `Grammar`, `Analysis`, `Terminal`, `Nonterminal`, `Production`, `Lr0`, and `Lr1` to assemble a fully indexed `Cmly_format.grammar`. `write` then opens the target file in binary mode, writes `"CMLY" ^ Version.version`, marshals the grammar with `output_value`, and closes the channel.

## Dependencies
It depends on `UnparameterizedSyntax`, `Grammar`, `Cmly_format`, `Stretch`, `Positions`, `Syntax`, `Action`, `Printer`, `Analysis`, `Front`, `Settings`, `Lr0`, and `Lr1`.

## Integration Points
This is invoked from `back.ml` when `Settings.cmly` is enabled. `cmly_read` is its counterpart, and both share the structural definitions from `cmly_format.ml`.

## Risks
The writer assumes all indexing modules (`Terminal.t2i`, `Production.p2i`, etc.) remain consistent with the arrays it emits. Because the file uses OCaml marshaling, structural changes require version coordination through `Version.version`.

## Test/Build Signals
Strong signals are successful round-trips through `cmly_read`, preservation of action expressions and keywords, correct handling of start productions with omitted semantic actions, and accurate LR transition/reduction snapshots.
