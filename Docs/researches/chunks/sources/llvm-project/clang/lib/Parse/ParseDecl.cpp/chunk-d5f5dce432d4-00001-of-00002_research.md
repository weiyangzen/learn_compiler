## `sources/llvm-project/clang/lib/Parse/ParseDecl.cpp`

Partial view of Clang’s declaration parser implementation. This chunk covers declaration specifiers, declarators, attributes, enum/struct bodies, initializer parsing, and several language-extension paths.

**Purpose**

Implements major pieces of `clang::Parser` for C/C++/ObjC/OpenCL/HLSL/CUDA declaration parsing. It converts token streams into parser-level structures such as `DeclSpec`, `Declarator`, `ParsedAttributes`, `LateParsedAttrList`, and then delegates semantic construction/checking to `Sema` through `Actions`.

**Important Symbols And Flows**

- `ParseTypeName`, `ParseSpecifierQualifierList`, `ParseDeclarationSpecifiers`: parse type names and declaration specifier sequences.
- `ParseDeclaration`, `ParseSimpleDeclaration`, `ParseDeclGroup`: top-level/member/block declaration entry points; distinguish templates, namespaces, using declarations, static asserts, HLSL buffers, simple declarations, and function definitions.
- `ParseDeclarator`, `ParseDeclaratorInternal`, `ParseDirectDeclarator`: core declarator grammar, including pointers, references, member pointers, blocks, pipes, parenthesized declarators, function/array chunks, C++ scopes, constructors, and abstract declarators.
- Attribute parsing is extensive:
  - GNU: `ParseGNUAttributes`, `ParseSingleGNUAttribute`, `ParseGNUAttributeArgs`
  - C++/C23-style handling and diagnostics: `DiagnoseProhibitedCXX11Attribute`, `ProhibitCXX11Attributes`
  - Microsoft: `ParseMicrosoftDeclSpecs`, `ParseMicrosoftDeclSpecArgs`, `ParseMicrosoftTypeAttributes`
  - Specialized attributes: availability, external source symbol, ObjC bridge related, Swift newtype, type tag, bounds, ptrauth, alignas.
- Late attribute support:
  - `LateParsedAttribute`, `LateParsedAttrList`
  - `ParseLexedCAttributeList`, `ParseLexedCAttributeTokens`, `ParseLexedTypeAttribute`
  - Used when attribute arguments must be parsed after function parameters or fields are known.
- Struct/union parsing:
  - `ParseStructDeclaration`
  - `ParseStructUnionBody`
  - Field callback pattern delegates field creation to `Actions.ActOnField`.
- Enum parsing:
  - `ParseEnumSpecifier`
  - `ParseEnumBody`
  - Handles scoped enums, fixed underlying types, opaque enum declarations, attributes, duplicate/skipped body logic, and enumerator initializers.
- Initialization:
  - `ParseDeclarationAfterDeclaratorAndAttributes`
  - Handles `=`, C++ direct initialization, braced initialization, uninitialized declarations, CUDA global-var init context, code completion, and for-range special handling.
- Error recovery helpers:
  - `SkipMalformedDecl`
  - `DiagnoseMissingSemiAfterTagDefinition`
  - `MightBeDeclarator`
  - many targeted diagnostics/fix-its.

**Dependencies**

Visible dependencies include Clang AST, Basic, Parse, Sema, and LLVM ADT utilities:

- AST/Sema types: `Decl`, `RecordDecl`, `VarDecl`, `ParmVarDecl`, `DeclSpec`, `Declarator`, `ParsedAttr`, `ParsedType`, `TypeResult`, `ExprResult`, `AvailabilityAttr`, `SemaCUDA`.
- Parser infrastructure: `BalancedDelimiterTracker`, `ParseScope`, `TentativeParsingAction`, `SuppressAccessChecks`, `PrettyDeclStackTraceEntry`, `ParenBraceBracketBalancer`.
- Preprocessor/source utilities: `Preprocessor`, `SourceManager`, `Lexer`, `Token`, `SourceLocation`, `CharSourceRange`.
- Generated/include-driven tables:
  - `clang/Parse/AttrParserStringSwitches.inc`
  - `clang/Basic/OpenCLImageTypes.def`
  - `clang/Basic/HLSLIntangibleTypes.def`
  - `clang/Basic/TransformTypeTraits.def`

**Integration Role**

This file sits between lexical/preprocessor token handling and semantic declaration construction. It recognizes language grammar and extension syntax, builds parser-side representations, and calls `Actions.*` for semantic effects such as creating declarations, checking types, finishing definitions, applying attributes, and producing code-completion results.

It is also a major recovery/diagnostics layer: many branches intentionally continue after malformed input, emit fix-its, or reinterpret tokens to keep later parsing useful.

**Risks And Fragile Areas**

- Attribute parsing is table-driven and syntax-sensitive; adding/changing attributes requires consistency with generated Attr tables and special parser cases.
- Late-parsed attributes are stateful and token-stream based. Incorrect token capture/reinjection can lose tokens or parse in the wrong scope.
- Declarator parsing uses tentative parsing and recursive descent with stack-space guards; small changes can affect ambiguity resolution, especially C++ constructors, direct initialization, member pointers, and abstract declarators.
- Language-option conditionals are dense: C++ versions, C23, ObjC, Microsoft extensions, OpenCL, HLSL, CUDA/HIP, WebAssembly, and fixed-point modes all alter grammar.
- Error recovery mutates tokens in some cases, such as keyword-to-identifier fallback and inserted semicolon recovery. These paths are easy to break with seemingly local changes.
- `ParseDeclarationSpecifiers` is a central switch with many side effects on `DeclSpec`; duplicate-specifier diagnostics and range tracking depend on precise token consumption.

**Study Notes**

Start by tracing a simple declaration through:

1. `ParseDeclaration`
2. `ParseSimpleDeclaration`
3. `ParseDeclarationSpecifiers`
4. `ParseDeclGroup`
5. `ParseDeclarator`
6. `ParseDeclarationAfterDeclaratorAndAttributes`
7. `Actions.ActOnDeclarator` / initializer handling

For attributes, study `ParseAttributes` first, then GNU attributes, then specialized handlers. For C++ ambiguity behavior, focus on `ParseImplicitInt`, `isDeclarationSpecifier`, `isConstructorDeclarator`, and `ParseDirectDeclarator`.

For ABI/binary-tooling relevance, note the parsing of calling conventions and target-sensitive type attributes: Microsoft calling conventions, pointer width/addressing modifiers, `__funcref`, OpenCL address spaces/image types, HLSL qualifiers/types, ptrauth qualifiers, vector/AltiVec types, extended integer types, and enum underlying types.
