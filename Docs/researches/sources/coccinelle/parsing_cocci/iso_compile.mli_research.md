# Research: sources/coccinelle/parsing_cocci/iso_compile.mli

## Purpose
This interface exposes the preprocessing pass that annotates isomorphisms for later matching.

## Important APIs/data structures
- `process : Iso_pattern.isomorphism -> unit`: mutates or enriches an isomorphism in place, rather than returning a new value.

## Control flow
The contract implies a one-step compilation stage:
1. caller constructs or parses an `Iso_pattern.isomorphism`,
2. invokes `process`,
3. continues using the same value in later isomorphism application.

## Dependencies
- Publicly depends on `Iso_pattern.isomorphism`, tying this module directly to the shape defined in `iso_pattern`.

## Integration points
- This module is upstream of actual isomorphism application and downstream of isomorphism parsing/assembly.
- Returning `unit` emphasizes side effects on shared AST/token state.

## Risks
- Side-effecting an imported type makes ordering important; callers must know to run compilation before using the isomorphism elsewhere.
- Any change to `Iso_pattern.isomorphism` propagates here immediately.

## Test/build signals
- Compile-time linkage to `Iso_pattern.isomorphism` enforces shape compatibility.
- Because the interface is one function, behavior is expected to be validated through end-to-end isomorphism tests rather than fine-grained API tests.
