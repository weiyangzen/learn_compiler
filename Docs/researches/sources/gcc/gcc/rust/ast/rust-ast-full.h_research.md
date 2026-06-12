# Research: sources/gcc/gcc/rust/ast/rust-ast-full.h

## Purpose
`rust-ast-full.h` is the umbrella include for the Rust AST subsystem. It provides one header that brings in all major AST definitions and related builtin-node support.

## Important APIs/data structures
There are no direct functions or classes declared here. The file’s API is its include set: `rust-ast.h`, `rust-ast-formatting.h`, `rust-expr.h`, `rust-item.h`, `rust-path.h`, `rust-pattern.h`, `rust-stmt.h`, `rust-type.h`, `rust-macro.h`, and `rust-builtin-ast-nodes.h`.

## Control flow
There is no runtime control flow. At compile time, this header expands to the full AST model, formatting helpers, builtin macro node declarations, and all category-specific node definitions. It is explicitly described as a “fast way of including all aspects of the AST.”

## Dependencies
The dependencies are exactly the direct includes above. The header therefore centralizes the most complete AST dependency footprint in this directory.

## Integration points
Several files in this work item include `rust-ast-full.h` when they need wide AST coverage: the builder, collector header, formatting implementation, and pointer visitor implementation all depend on it. It acts as the convenience boundary for code that values simplicity over minimal include cost.

## Risks
The obvious tradeoff is compile-time weight and coupling. Any translation unit that includes this header becomes sensitive to almost the entire AST schema, so small AST edits can trigger broad recompilation. It also makes it easier for code to depend on more of the AST than it strictly needs.

## Test/build signals
This header is tiny and guarded by `RUST_AST_FULL_H`, so its correctness is primarily measured by successful compilation of includers. Because it aggregates so much, it serves as a practical smoke point for broad AST header compatibility.
