# Research: sources/coccinelle/engine/ctltotex.ml

## Purpose
This module renders Coccinelle CTL formulas into a standalone LaTeX document. It is a presentation layer for debugging and documentation of the rule-to-CTL lowering pipeline rather than part of matching or transformation.

## Important APIs/Data Structures
- `module CTL = Ast_ctl` anchors the implementation on the generic CTL AST.
- `prelude` and `postlude` define the fixed LaTeX wrapper.
- `ctl2c` is the core pretty-printer from CTL nodes to `(string * width_counter)`.
- `pred2c` converts `Lib_engine.predicate` values into TeX-friendly text.
- `totex : string -> Ast_cocci.rule list -> (Lib_engine.ctlcocci * 'a) list list -> unit` writes the final file.

## Control Flow
`totex` opens the destination, emits the prelude, iterates `rules` and their CTL lists with `List.iter2`, calls `ctltotex` per rule, then emits the postlude and closes the channel. `ctltotex` prints the original SmPL rule in a verbatim block and then formats each CTL formula through `ctl2c`. `ctl2c` is a recursive descent printer with helper wrappers (`wrap`, `andwrap`, `orwrap`, `pathwrap`, `existswrap`, `letwrap`) to control parentheses and line breaking.

## Dependencies
It depends on `Ast_ctl` for CTL constructors, `Lib_engine` for predicates, and `Pretty_print_cocci` for converting rules and rule elements back to text. Output is written with standard OCaml I/O and `Printf`.

## Integration Points
`sources/coccinelle/engine/main.ml` uses this module as the executable backend for the small CTL-to-TeX tool. The predicate rendering logic must stay aligned with the predicate set defined in `lib_engine.ml`; otherwise added predicates will fail to print correctly or lose information.

## Risks
`List.iter2` assumes the rule list and CTL list have identical lengths. The printer raises `failwith` on `CTL.XX`, so upstream lowering must never leave placeholder nodes in printable output. Formatting is width-heuristic only; long terms can still produce awkward TeX layouts.

## Test/Build Signals
`sources/coccinelle/engine/tests/Makefile` builds `test1.tex` and `test2.tex` by running the engine executable and then `latex`, which is the clearest direct signal that this formatter is exercised. The module also implicitly depends on LaTeX packages declared in the hard-coded prelude.
