# Research: sources/coccinelle/tools/extract_c_and_res.ml

## Purpose
This OCaml tool implements the `extract_c_and_res` command/helper in Coccinelle’s `tools` area. It packages a focused batch utility around repository analysis, transformation support, or distributed execution workflows rather than the main semantic engine.

## Important APIs/data structures
Key functions/values: ex_kmallocmemset, ex_new_driver, ex_delete_driver, main, args, options, usage_msg, _. Visible module dependencies/usages: Common, Filename, Sys, Arg, List.

## Control flow
Control flows through a small sequence of helper functions, notably ex_kmallocmemset, ex_new_driver, ex_delete_driver, main, args, options. A top-level `Arg.parse` stage gathers CLI configuration before the main processing pipeline runs.

## Dependencies
It depends on OCaml modules such as Common, Filename, Sys, Arg, List.

## Integration points
This tool integrates with the broader Coccinelle workflow as an auxiliary command, not as the core matcher.

## Risks
Module-level mutable refs make CLI parsing and repeated embedding less predictable than a pure functional interface.

## Test/build signals
Build health is signaled first by successful OCaml compilation inside the `sources/coccinelle/tools` build targets. Runtime validation then comes from invoking the resulting utility with representative inputs and checking emitted reports or generated files.
