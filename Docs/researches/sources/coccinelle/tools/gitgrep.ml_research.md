# Research: sources/coccinelle/tools/gitgrep.ml

## Purpose
This OCaml tool implements the `gitgrep` command/helper in Coccinelle’s `tools` area. It packages a focused batch utility around repository analysis, transformation support, or distributed execution workflows rather than the main semantic engine.

## Important APIs/data structures
Key functions/values: prefix, grouped, maxlen, space, matches, match_one, res, changed, badgits, add. Visible module dependencies/usages: Str, List, String, Sys, Printf, Array. Declared data structures: dir, orientation, res.

## Control flow
Control flows through a small sequence of helper functions, notably prefix, grouped, maxlen, space, matches, match_one. The implementation streams file content and folds results into lists or maps, then emits reports or derived artifacts. External command execution is part of the pipeline, so the tool mixes pure analysis with shell-driven side effects.

## Dependencies
It depends on OCaml modules such as Str, List, String, Sys, Printf, Array. Regular-expression parsing via `Str` is a notable dependency and shapes much of the text-processing logic. It also depends on host-process behavior and shell tools for some of its side effects.

## Integration points
This tool integrates with the broader Coccinelle workflow as an auxiliary command, not as the core matcher.

## Risks
Shell command construction introduces quoting, path, and environment sensitivity. Module-level mutable refs make CLI parsing and repeated embedding less predictable than a pure functional interface. The implementation relies on ad hoc regular-expression parsing, which is concise but brittle when input formats drift.

## Test/build signals
Build health is signaled first by successful OCaml compilation inside the `sources/coccinelle/tools` build targets.
