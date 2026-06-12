# Research: sources/coccinelle/tools/dumper.ml

## Purpose
This OCaml tool implements the `dumper` command/helper in Coccinelle’s `tools` area. It packages a focused batch utility around repository analysis, transformation support, or distributed execution workflows rather than the main semantic engine.

## Important APIs/data structures
Key functions/values: dump, get_fields, is_list, s, get_list, opaque, fields, clasz. Visible module dependencies/usages: Printf, Obj, W, M, Block, List, String, Object.

## Control flow
Control flows through a small sequence of helper functions, notably dump, get_fields, is_list, s, get_list, opaque.

## Dependencies
It depends on OCaml modules such as Printf, Obj, W, M, Block, List, String, Object.

## Integration points
This tool integrates with the broader Coccinelle workflow as an auxiliary command, not as the core matcher.

## Risks
These utilities are small but operationally sensitive: they often assume a specific input format, repository layout, or surrounding build environment.

## Test/build signals
Build health is signaled first by successful OCaml compilation inside the `sources/coccinelle/tools` build targets.
