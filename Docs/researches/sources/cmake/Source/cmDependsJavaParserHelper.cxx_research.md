# Research: sources/cmake/Source/cmDependsJavaParserHelper.cxx

## Purpose
Implements helper logic for the Java lexer/parser pair that extracts referenced classes, imported packages, and the set of `.class` files produced by a Java source file, including nested classes.

## Important APIs/Data Structures
- Parsing entry points: `ParseString` and `ParseFile`.
- Lexer support: `AllocateParserType`, `PrepareElement`, `LexInput`, `Error`, `DeallocateParserType`.
- Semantic hooks: `AddClassFound`, `AddPackagesImport`, `StartClass`, `EndClass`, `UpdateCombine`, `GetFilesProduced`.
- `CurrentClass` tree models top-level and nested generated classes.

## Control Flow
`ParseFile` reads the full file into memory and delegates to `ParseString`. `ParseString` initializes the flex scanner, runs `cmDependsJava_yyparse`, optionally prints verbose diagnostics, and then clears parser-owned allocations. During parsing, semantic callbacks accumulate imports, discovered class references, and a class-stack tree used later to derive produced class-file names.

## Dependencies
Depends on the generated Java lexer, file streams, `cmSystemTools`, string helpers, and the external parser function `cmDependsJava_yyparse`.

## Integration Points
This helper is the state object passed through `YY_EXTRA_TYPE` into the lexer/parser. It bridges generated parser actions with CMake's Java dependency analysis data structures.

## Risks
Memory ownership is partly manual: parser token strings are tracked through `Allocates` and `UnionsAvailable`, while class-stack consistency failures call `abort()`. The parser reads whole files into memory and is sensitive to grammar/lexer assumptions.

## Test/Build Signals
Good signals include parsing nested classes, package/import tracking, duplicate class suppression, verbose output paths, and malformed-input error reporting. The abort-on-invariant-violation branches merit parser-focused regression tests.
