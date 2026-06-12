# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-full.h

## Purpose
`rust-hir-full.h` is the umbrella include for full Rust HIR definitions. It exists to give a translation unit one stable entry point for the full HIR object model instead of requiring a manual list of component headers.

## Important APIs/Data Structures
The file defines no classes or functions of its own. Its effective API is the include set: `rust-hir.h`, `rust-hir-expr.h`, `rust-hir-item.h`, `rust-hir-path.h`, `rust-hir-pattern.h`, `rust-hir-stmt.h`, and `rust-hir-type.h`. That means including this header opts the consumer into the complete HIR declaration surface.

## Control Flow
There is no runtime control flow. The relevant behavior is preprocessor/include flow: the umbrella header sequences the core HIR headers into a single dependency boundary. This is a compile-time convenience layer.

## Dependencies
Its dependencies are exactly the seven included HIR headers. In practice, that makes `rust-hir-full.h` a high-fan-in gateway into most HIR subsystems and all of the downstream dependencies those headers bring with them.

## Integration Points
This file integrates with implementation files or APIs that truly need the whole HIR graph available. It complements `rust-hir-full-decls.h`, which serves the opposite use case of lightweight forward declarations. The two together suggest a deliberate split between declaration-time and definition-time dependency management in the Rust frontend.

## Risks
Umbrella headers are easy to use but expensive if included casually. Any unnecessary inclusion increases compile-time coupling and rebuild cost. This file also centralizes the full-HIR composition contract, so if one core HIR header is omitted or reordered incompatibly, downstream failures can be widespread.

## Test/Build Signals
The file has no direct tests or executable code. Its build signal is that successful inclusion should make the entire HIR surface available. Because it is pure includes with a standard guard, failures here would usually appear as compile errors caused by missing declarations or include-order issues elsewhere.
