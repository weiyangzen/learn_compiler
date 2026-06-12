# Research: sources/coccinelle/bundles/parmap/parmap/example/topnat.ml

## Purpose
Minimal native toplevel example showing how to load Parmap dynamically and invoke a simple parallel map from `ocamlnat`.

## Important APIs/Data Structures
- Loads `unix.cmxs`, `bigarray.cmxs`, and `parmap.cmxs`.
- Helper `mkn` builds a descending integer list.
- Final expression runs `Parmap.parmap` on that list and prints the result length.

## Control Flow
This is a script-style file: load dependencies, build input, invoke `Parmap.parmap ~ncores:2`, and print a simple success metric.

## Dependencies
Requires the native toplevel plus shared-object builds of `unix`, `bigarray`, and `parmap`.

## Integration Points
Useful as a smoke test for dynamic loading and interactive use, especially when verifying that native shared artifacts were built correctly.

## Risks
It assumes `ocamlnat` and `.cmxs` artifacts are available, which is environment-sensitive. The example is tiny and does not exercise error handling or ordering semantics.

## Test/Build Signals
Success means the script loads without linker errors and prints the expected list length for the mapped input.
