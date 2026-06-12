# Research: sources/coccinelle/tools/dir_stats.ml

## Purpose
This OCaml tool implements the `dir_stats` command/helper in Coccinelle’s `tools` area. It packages a focused batch utility around repository analysis, transformation support, or distributed execution workflows rather than the main semantic engine.

## Important APIs/data structures
Key functions/values: collect, info, loop, l, split, acc, res, detect_alloc_free, try_add, iterate. Visible module dependencies/usages: String, List, Str, Filename, Hashtbl, Printf, Arg.

## Control flow
Control flows through a small sequence of helper functions, notably collect, info, loop, l, split, acc. A top-level `Arg.parse` stage gathers CLI configuration before the main processing pipeline runs. The implementation streams file content and folds results into lists or maps, then emits reports or derived artifacts.

## Dependencies
It depends on OCaml modules such as String, List, Str, Filename, Hashtbl, Printf, Arg. Regular-expression parsing via `Str` is a notable dependency and shapes much of the text-processing logic.

## Integration points
This tool integrates with the broader Coccinelle workflow as an auxiliary command, not as the core matcher.

## Risks
Module-level mutable refs make CLI parsing and repeated embedding less predictable than a pure functional interface. The implementation relies on ad hoc regular-expression parsing, which is concise but brittle when input formats drift.

## Test/build signals
Build health is signaled first by successful OCaml compilation inside the `sources/coccinelle/tools` build targets. Runtime validation then comes from invoking the resulting utility with representative inputs and checking emitted reports or generated files.
