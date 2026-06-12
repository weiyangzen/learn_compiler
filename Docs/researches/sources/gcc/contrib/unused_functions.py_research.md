# Research: sources/gcc/contrib/unused_functions.py

## Purpose
This maintainer script scans object files and archives to find globally visible symbols that are defined but never referenced externally, helping identify functions or objects that could potentially be made `static`.

## Important APIs/data structures
The main functions are `usage`, `dbg`, `get_symbols`, `walker`, and `resolve`. Important data structures are the per-file symbol maps returned by `get_symbols`, the aggregate program maps `oprog`/`nprog`, the temporary extraction directory `tmpd`, and the resolved external-use set returned by `resolve`.

## Control flow
Argument parsing separates verbosity, paths, and optional extra `readelf` arguments after `--`. `walker` recursively traverses directories, handles `.a` archives by extracting them or listing thin-archive members, and records symbol tables for `.o` files using `readelf -W -s` piped through `c++filt`. `resolve` then compares every pair of files, marks symbols that are used across file boundaries, prunes resolved symbols as a speed optimization, and the final loop prints remaining externally declared but externally unused definitions.

## Dependencies
The script depends on `readelf`, `c++filt`, `ar`, shell-level filesystem tools, and Python's `tempfile` and `subprocess` support. Symbol semantics are ELF-oriented because parsing is built around `readelf -s` output fields.

## Integration points
It is a post-build analysis tool for GCC object trees and archives. The examples in the header show intended use against GCC front-end object directories, often with additional grep filtering to suppress known noise like generated symbols.

## Risks
Command assembly is fragile because `get_symbols` builds a string and splits on spaces, so file names or extra options containing spaces will misparse. The pairwise `resolve` algorithm is quadratic in the number of object files, which can get expensive on large trees. The heuristic also ignores non-default visibility and some aliasing cases, so the report is advisory rather than definitive.

## Test/build signals
The script's practical signal is the emitted list of candidate symbols. Warnings from `readelf` or `c++filt`, archive extraction failures, or unexpected empty results on a known object set are signs that the environment or object format does not match the script's assumptions.
