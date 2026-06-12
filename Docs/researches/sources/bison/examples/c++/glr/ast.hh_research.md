# Research: sources/bison/examples/c++/glr/ast.hh

## Purpose
This header provides a tiny type-erased AST representation for the C++ GLR example. Its purpose is to give the grammar a lightweight printable node model without hard-coding every node type into the parser's semantic type.

## Important APIs/Data Structures
The central types are `Node`, `NodeInterface`, `NodeImpl<T>`, `Nterm`, and `Term`. `Node` owns a `std::shared_ptr<NodeInterface>` and exposes `operator bool` plus `print`; `NodeImpl<T>` is the type-erasure adapter; `Nterm` stores a symbolic form and up to three children; `Term` stores leaf text.

## Control Flow
Construction flows through templated `Node` constructors that wrap arbitrary values in `NodeImpl`. Printing dispatches virtually through `NodeInterface::print`, while `Nterm` and `Term` format themselves through `operator<<`. The optional `#ifdef TEST` block builds a few sample trees and prints them.

## Dependencies
It depends on standard C++ headers such as `<memory>`, `<iostream>`, and `<cstddef>`, and on modern language features including forwarding references and `std::enable_if_t`. No project-specific headers are required, which keeps the example self-contained.

## Integration Points
The header is an integration point for the GLR C++ example configured in `sources/bison/examples/c++/glr/local.mk`; that local.mk ships `ast.hh` as a distributed source while generated parser files are built in the build tree. The AST design matches the ambiguous parse-tree printing needs of the GLR example.

## Risks
Type erasure trades simplicity for indirectness: debugging concrete value types or ownership can be harder than with a closed AST variant. Because children are stored as `Node` values backed by shared pointers, cyclic ownership would be problematic if ever introduced.

## Test/Build Signals
The primary build signal is that the header is listed as `dist_%C%_c___types_SOURCES` in the Automake fragment, meaning it is a required shipped input to the example. The `TEST` main also acts as a small compile-time smoke path for manual verification.
