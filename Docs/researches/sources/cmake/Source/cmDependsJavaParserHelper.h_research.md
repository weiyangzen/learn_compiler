# Research: sources/cmake/Source/cmDependsJavaParserHelper.h

## Purpose
Declares the stateful helper used by CMake's Java parser to discover class dependencies and generated class outputs from Java source text.

## Important APIs/Data Structures
- Public parse methods: `ParseString`, `ParseFile`.
- Lexer/parser bridge methods: `AllocateParserType`, `LexInput`, `Error`, `PrepareElement`, `CheckEmpty`, `DeallocateParserType`.
- Semantic callbacks: `AddClassFound`, `StartClass`, `EndClass`, `AddPackagesImport`, `UpdateCombine`.
- Accessors: `GetClassesFound`, `GetFilesProduced`, and package/combine state getters/setters.
- Defines `YYSTYPE`, `YY_EXTRA_TYPE`, and `YY_DECL` for the generated parser.

## Control Flow
The class acts as shared mutable state through a parse: input buffering feeds the lexer, semantic callbacks build dependency/output metadata, and `GetFilesProduced` serializes the nested-class tree into emitted file stems.

## Dependencies
Uses STL containers, `std::unique_ptr<char[]>` for token allocations, and parser integration macros expected by flex/bison-generated sources.

## Integration Points
This header is tightly coupled to the generated Java lexer/parser. It defines the extra scanner state type and the token value type they both consume.

## Risks
Because parser callbacks mutate many internal counters and stacks, any grammar changes must keep these invariants aligned. The interface exposes raw `char*` token handling, which is more fragile than pure `std::string` ownership.

## Test/Build Signals
Compilation against the generated parser is the first signal. Runtime tests should validate nested classes, package-qualified names, imports, and parser state cleanup.
