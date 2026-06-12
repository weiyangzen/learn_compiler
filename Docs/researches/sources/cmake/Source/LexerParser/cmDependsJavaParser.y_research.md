# Research: sources/cmake/Source/LexerParser/cmDependsJavaParser.y

## Purpose

This file is the authored Bison grammar for CMake's Java dependency parser. Its goal is not to build a full Java AST, but to parse enough of the Java language to discover dependency-relevant symbols: package declarations, imports, class/interface declarations, and referenced class names that should feed Java dependency scanning.

## Important APIs/data structures

- Bison configuration:
  - `%define api.pure`: makes the parser reentrant.
  - `%lex-param {yyscan_t yyscanner}` and `%parse-param {yyscan_t yyscanner}`: thread the scanner handle through lexer and parser actions.
  - `%define parse.error verbose`: requests detailed syntax-error text.
- `yyGetParser`: macro resolving to `cmDependsJava_yyget_extra(yyscanner)`, giving semantic actions access to the helper object.
- Semantic helper macros:
  - `jpElementStart(cnt)`: initializes the current semantic value via `PrepareElement(&yyval)`.
  - `jpCheckEmpty(cnt)`: asks the helper to inspect the reduction stack and confirm expected value consumption.
  - `jpStoreClass(str)`: shorthand for `AddClassFound(str)` plus `DeallocateParserType`.
- Core helper API touched by grammar actions:
  - `AddClassFound`
  - `UpdateCombine`
  - `GetCurrentCombine`
  - `SetCurrentCombine`
  - `SetCurrentPackage`
  - `AddPackagesImport`
  - `StartClass`
  - `EndClass`
  - `DeallocateParserType`
  - `Error`
- Semantic value pattern:
  - The grammar uses `$<str>` values for identifiers and qualified names.
  - Most nonterminals do not preserve structured values; actions usually zero `$<str>$` after extracting the dependency signal they need.

## Control flow

The grammar begins at `Goal -> CompilationUnit` and covers a large Java subset: literals, names, types, class/interface declarations, members, blocks, statements, expressions, array constructs, method invocations, and object creation. This breadth exists mainly so normal Java source parses cleanly while dependency-relevant constructs are intercepted.

The most significant semantic flows are:

- Name assembly:
  - `Identifier` returns a string token from `jp_NAME`.
  - `Name`, `SimpleName`, and `QualifiedName` propagate or extend those strings.
  - `QualifiedName` is the central combination rule: it records the left side with `AddClassFound`, combines left and right with `UpdateCombine`, frees the old left string, and exposes the combined name through `GetCurrentCombine()`.
- Package/import extraction:
  - `PackageDeclaration` calls `SetCurrentPackage` with the parsed name.
  - `SingleTypeImportDeclaration` passes the parsed name to `AddPackagesImport`.
  - `TypeImportOnDemandDeclaration` appends `".*"` and then calls `AddPackagesImport`.
- Class/interface lifecycle:
  - `ClassHeader` and `InterfaceHeader` call `StartClass` on the declared identifier.
  - `ClassDeclaration` and `InterfaceDeclaration` call `EndClass` after the body closes.
- Dependency collection:
  - `ClassOrInterfaceType`, `ArrayType` on named types, and `New: Name jp_DOT jp_NEW` call `jpStoreClass`, which records the class name and immediately frees the owned string.
  - Various other reductions deliberately deallocate name strings once the grammar no longer needs them, especially method invocation, field access, and array access forms.

Most other productions serve as structural coverage. Their actions follow a repeated template:

- `jpElementStart(n)`
- optional `jpCheckEmpty(n)`
- set `$<str>$ = 0`
- `SetCurrentCombine("")`

That pattern indicates the grammar is designed to preserve parser correctness and helper-side bookkeeping, while only a small subset of productions mutate dependency state.

## Dependencies

- `cmConfigure.h` plus standard C/C++ headers for generated parser compatibility.
- `cmDependsJavaParserHelper.h`: defines the helper object that stores current package/class context and collects discovered dependencies.
- `cmDependsJavaLexer.h`: provides `yyscan_t`, tokenization entry points, and access to the helper through the scanner extra payload.
- Bison itself: the header comment gives the regeneration command that emits `cmDependsJavaParser.cxx` and `cmDependsJavaParserTokens.h`.
- A matching Flex lexer is implied by the shared `jp_*` token set and the use of `YY_DECL`.

## Integration points

- The grammar’s semantic actions are tightly integrated with `cmDependsJavaParserHelper`; meaningful parser output is emitted through helper method calls, not through returned nonterminal values.
- The token list must stay synchronized with the lexer. Any addition, removal, or renumbering of `jp_*` tokens requires coordinated lexer/parser regeneration.
- The generated artifacts are:
  - `sources/cmake/Source/LexerParser/cmDependsJavaParser.cxx`
  - `sources/cmake/Source/LexerParser/cmDependsJavaParserTokens.h`
- The parser is reentrant and scanner-driven, so external callers integrate through a configured `yyscan_t` rather than global parser state.

## Risks

- The file is broad enough to parse much of Java, but it is still a handcrafted dependency grammar rather than a standards-maintained Java front-end. Language evolution could outpace the token set and productions.
- There are concrete semantic-action inconsistencies that look maintenance-sensitive:
  - `ClassHeader Interfaces ClassBody` reduces three symbols but calls `jpCheckEmpty(2)`.
  - `BlockStatements BlockStatement` uses `jpElementStart(1)` on a two-symbol reduction and then `jpCheckEmpty(2)`.
  - `LocalVariableDeclarationStatement` and `LocalVariableDeclaration` similarly call `jpElementStart(1)` despite larger right-hand sides.
  - `SwitchStatement`, `SwitchBlock`, and `CastExpression: '(' Name Dims ')' UnaryExpressionNotPlusMinus` only call `jpElementStart(...)` and skip the usual `jpCheckEmpty` plus combine reset, which may be intentional but is inconsistent with the surrounding pattern.
- Manual memory management is pervasive. Any production that forgets `DeallocateParserType` after consuming a string semantic value could leak; any mistaken double-release would be helper-defined undefined behavior.
- `QualifiedName` mutates helper-side “current combine” state as names are built. Incorrect resets could cause one parse context to bleed into the next reduction.
- `YYMAXDEPTH` is explicitly raised to `1000000`, which reduces stack-overflow risk from deeply nested input but increases worst-case parser memory consumption.

## Test/build signals

- The source comment documents the exact regeneration command:
  `bison --name-prefix=cmDependsJava_yy --defines=cmDependsJavaParserTokens.h -ocmDependsJavaParser.cxx cmDependsJavaParser.y`
- `%define parse.error verbose` is a runtime diagnostic signal: syntax errors should provide richer messages during scanner/parser integration tests.
- The grammar repeatedly invokes helper validation through `jpCheckEmpty`, which suggests the helper is being used as an internal consistency checker during parsing, not just a data sink.
- The file itself contains no test cases, but the large coverage of statement and expression productions is a build signal that the parser is expected to accept realistic Java compilation units rather than only declaration stubs.
