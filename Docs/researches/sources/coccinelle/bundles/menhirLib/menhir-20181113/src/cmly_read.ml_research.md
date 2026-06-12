# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/cmly_read.ml

## Purpose
This module reads `.cmly` files, validates their versioned magic header, and exposes the serialized grammar through the high-level `Cmly_api.GRAMMAR` interface.

## Important APIs/Data Structures
- `exception Error of string` reports invalid or damaged files.
- `read` exists in both channel and filename forms and returns `Cmly_format.grammar`.
- `Index` packages integer intervals as `INDEXED` modules with bounds checks and tabulation.
- `Make` wraps a loaded `grammar` record into the full `GRAMMAR` API, including pretty-printers.
- `Read` is the end-user functor from filename to `Cmly_api.GRAMMAR`.

## Control Flow
Binary reading first checks the `"CMLY" ^ Version.version` magic prefix, then deserializes the remaining OCaml value with `input_value`. `Make` projects arrays and records into typed modules such as `Terminal`, `Production`, and `Lr1`, and defines the pretty-printing logic used by SDK consumers. The filename wrapper ensures channels close on both success and failure.

## Dependencies
It depends on `Stdcompat`, `Cmly_format`, `Cmly_api`, `Version`, `Format`, and standard marshaling primitives.

## Integration Points
It is the consumer side of `cmly_write` and the implementation of the public SDK API described in `cmly_api.ml`. The backend driver keeps it typechecked even when only writing `.cmly` files.

## Risks
The format relies on OCaml marshaling, so version mismatches or damaged files surface at runtime. `mangled_nonterminal` currently prints `Nonterminal.name`, not the mangled variant, which may be surprising to API users expecting the mangled printer to differ.

## Test/Build Signals
Key tests are invalid magic rejection, damaged-file rejection, successful read/write round-trips, index bounds checks in `Index.of_int`, and correctness of pretty-printer alignment for item sets.
