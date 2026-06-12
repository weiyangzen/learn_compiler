# Research: sources/coccinelle/extra/kbuild.mli

## Purpose
This interface exposes the kbuild metadata model and the helper functions needed to parse, generate, validate, and query it.

## Important APIs/Data Structures
- Public types: `kbuild_info`, `directory`, `group`.
- Public functions for parse/unparse, naive generation, depcocci-based generation, consistency checking, group lookup, and directory adjustment.

## Control Flow
The interface makes it clear that the module supports both batch metadata generation and runtime lookup of relevant file groups for a set of directories.

## Dependencies
It depends on `Common` for the `filename` type alias and is intended for external tooling as well as the main CLI.

## Integration Points
The comments mention `tools/meta_files`, and `enter.ml` consumes the runtime lookup functions during `--dir` processing with kbuild metadata.

## Risks
The interface presents `generate_less_naive_kbuild_info` as a stable API even though the implementation’s Makefile understanding is partial.

## Test/Build Signals
Compilation covers the data-model contract. Real validation requires representative metadata files or kernel-like directory layouts.
