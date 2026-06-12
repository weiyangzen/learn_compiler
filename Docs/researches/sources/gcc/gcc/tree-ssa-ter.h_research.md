# Research: sources/gcc/gcc/tree-ssa-ter.h

## Purpose
`tree-ssa-ter.h` is the narrow public interface for Temporary Expression Replacement. It exists to expose TER discovery to the rest of the SSA/out-of-SSA pipeline without leaking the internal bitmap tables and block-local analysis machinery from `tree-ssa-ter.cc`.

## Important APIs and data structures
This header exports exactly two APIs:
- `bitmap find_replaceable_exprs (var_map);`
- `void dump_replaceable_exprs (FILE *, bitmap);`

The significant data structures are therefore not defined here but implied by the signatures:
- `bitmap` is the carrier for the set of SSA versions approved for replacement.
- `var_map` is the partition/coalescing map TER needs to reason about out-of-SSA hazards.

The absence of any struct or class declaration is itself meaningful: callers are intentionally not allowed to depend on TER's internal dependency tables, kill lists, or per-block state.

## Control flow
There is no executable logic in the header. Control flow enters TER through `find_replaceable_exprs`, which computes the replacement set, and optionally through `dump_replaceable_exprs`, which reports that set for dumps or debugging. The header establishes a one-way control relationship: clients invoke TER, but TER retains ownership of all analysis details.

## Dependencies
The header depends on prior inclusion of GCC types that make `bitmap`, `FILE`, and `var_map` visible. It does not include those dependencies itself, so it is a lightweight declaration header intended for inclusion inside source files that are already in GCC's internal compilation environment.

Its tight coupling is with `tree-ssa-ter.cc`, which implements both declarations. There are no visible dependencies on the jump-threading files in this work item.

## Integration points
The integration surface is intentionally small:
- Any pass that has a `var_map` and wants TER discovery can call `find_replaceable_exprs`.
- Any dump/debug path that wants to print the result bitmap can call `dump_replaceable_exprs`.

This makes the header a stable seam between TER analysis and the later out-of-SSA transformation code. It also implies that alternative TER implementations would need to preserve the bitmap-based contract.

## Risks
The main risk in a header this small is not algorithmic but contractual:
- Because the header does not document ownership semantics for the returned `bitmap`, callers must already know GCC's bitmap lifetime conventions.
- Because required types are not included directly, misuse or include-order mistakes can surface as compile failures elsewhere.
- Any future expansion of TER that needs richer result metadata would require changing this interface, since a bare bitmap cannot describe why a replacement was accepted or rejected.

## Test/build signals
Build success for this header is mostly about include hygiene: translation units including it must already have `bitmap`, `FILE`, and `var_map` in scope. Runtime signal is similarly simple: successful calls to `find_replaceable_exprs` and coherent dump output from `dump_replaceable_exprs` prove the header matches the implementation.

Given how small the surface is, the most useful regression signals are link-time and dump-time: the functions must resolve from `tree-ssa-ter.cc`, and dump output must remain consistent with the replacement bitmap that downstream out-of-SSA code consumes.
