# Research: sources/coccinelle/commons/ocamlextra/dumper.mli

## Purpose
`ocamlextra/dumper.mli` exposes the minimal public interface for the generic dumping utility: a polymorphic function that turns arbitrary OCaml values into strings for debugging output.

## Important APIs/data structures
- Only exported API: `val dump : 'a -> string`.
- No public data structures, exceptions, or auxiliary types are exposed.

## Control flow
- The interface intentionally hides all runtime-representation logic from callers.
- Consumers treat `dump` as a pure formatting function, even though the implementation uses low-level `Obj` inspection internally.

## Dependencies
- The signature itself has no explicit module dependencies beyond the OCaml type system.
- It is implemented by `dumper.ml`, which relies on `Obj`.

## Integration points
- Used by `Common` and any debugging/test code that wants generic structural rendering without custom printers.
- The tiny surface makes it easy to vendor, inline, or swap while keeping call sites stable.

## Risks
- The polymorphic type hides implementation hazards: callers may assume `dump` is safe for every value shape, but cyclic or unusual runtime values remain risky in practice.
- Because only one opaque API is exposed, users cannot control formatting depth or specialized rendering.

## Test/build signals
- No tests or build notes are included.
- The minimal interface suggests `dumper` is treated as a leaf utility with a stable contract.
