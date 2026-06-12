# Chunk Research: chunk_521f00e60a48_0001

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp2.cc`
Line range: 1-6064

## Scope and Role

This chunk is the first 6064 lines of the generated GNU Modula-2 `mcp2` parser. It contains the file prologue, includes, parser-wide typedefs and globals, all local parser forward declarations, generated grammar comments for the full file, and implementations from parser error handling through expression/type/declaration fragments and statement parsing up to `CaseLabels`. The chunk ends immediately before the implementation of `WhileStatement`, so loop, procedure/module definition, definition-module tail, asm parsing, the public `mcp2_CompilationUnit`, and module init/fini are cross-chunk.

The visible code is a recursive-descent parser over `mcLexBuf_currenttoken`. Most functions accept three 32-bit stop-set masks (`mcp2_SetOfStop0`, `mcp2_SetOfStop1`, `mcp2_SetOfStop2`) and pass augmented masks downward for syntax recovery. Semantic work is deliberately sparse in this chunk: it mostly records current identifiers, module/procedure/type context, imports, scopes, and enumeration nodes through the `decl` API while grammar recognition and token recovery dominate.

## Visible APIs and Entry Points

- Public declarations visible here are `extern "C" bool mcp2_CompilationUnit(void)` plus `_M2_mcp2_init` and `_M2_mcp2_fini` declarations later in the file; their definitions are outside this line range.
- Core local parser helpers implemented in this chunk include `ErrorString`, `ErrorArray`, `checkEndName`, `DescribeStop`, `DescribeError`, `SyntaxError`, `SyntaxCheck`, `WarnMissingToken`, `MissingToken`, `CheckAndInsert`, `InStopSet`, `PeepToken`, `Expect`, `Ident`, `string`, `Integer`, `Real`, and `registerImport`.
- Top-level unit dispatch implemented here includes `FileUnit`, `ProgramModule`, `ImplementationModule`, and `ImplementationOrProgramModule`; `DefinitionModule` is declared and grammar-commented here but implemented after this chunk.
- Constant/expression grammar implemented here includes `Number`, `Qualident`, `ConstantDeclaration`, `ConstExpression`, `Relation`, `SimpleConstExpr`, `UnaryOrConstTerm`, `AddOperator`, `ConstTerm`, `MulOperator`, `ConstFactor`, `ConstString`, constructor/component parsing, const actual parameters, and GCC-style `__ATTRIBUTE__ __BUILTIN__` constant attributes.
- Type and field grammar implemented here includes alignment directives, `TypeDeclaration`, `Type`, `SimpleType`, enumeration and identifier lists, subranges, arrays, records, record pragmas, field-list sequences, variant records, sets, pointers, procedure types, formal type lists, formal return types, procedure type parameters, variable declarations, definition-variable declarations, and designators.
- Runtime expression and statement grammar implemented here includes `Designator`, `SubDesignator`, `ArrayExpList`, `ExpList`, `Expression`, `SimpleExpression`, `UnaryOrTerm`, `Term`, `Factor`, `SetOrDesignatorOrFunction`, `SimpleDes`, `ActualParameters`, `ExitStatement`, `ReturnStatement`, `Statement`, `RetryStatement`, `AssignmentOrProcedureCall`, `StatementSequence`, `IfStatement`, `CaseStatement`, `CaseEndStatement`, `Case`, `CaseLabelList`, and `CaseLabels`.
- Silent constant-expression variants are implemented from `SilentConstExpression` through `SilentExpList`. Despite the name, they still use `Expect` and parser error reporting; they mainly parse a variant grammar that uses silent nonterminal names and slightly different attribute-expression shape.

## Core State

- `WasNoError` is set false by `ErrorString`; the successful parse return path is outside this chunk, but this flag is the visible parse-status accumulator.
- `curident` is updated by `Ident` from `mcLexBuf_currentstring` via `nameKey_makekey`. Every grammar production that consumes an identifier relies on this global for immediate semantic side effects.
- `typeDes` and `typeExp` are declared for type-resolution side effects. `typeDes` is set by visible `TypeDeclaration` and `DefVariableDeclaration`; `typeExp` is mostly used by definition-module routines declared in this chunk and implemented later.
- `curproc` and `curmodule` are parser context globals. `curmodule` is set by program and implementation module parsing, and `curproc` is declared for procedure-heading code implemented later.
- Stop sets are split into three integer bitfields based on token enum ranges: tokens below `mcReserved_arraytok`, tokens from `mcReserved_arraytok` to before `mcReserved_recordtok`, and tokens from `mcReserved_recordtok` upward. All visible recovery tests assume these enum ranges stay aligned with the generated bit calculations.

## Control Flow

- Parsing starts in the later `mcp2_CompilationUnit`, which is expected to call `FileUnit`. In this chunk, `FileUnit` dispatches on `DEFINITION`, `IMPLEMENTATION`, or `MODULE`, reporting a generated expectation string otherwise.
- `ProgramModule` consumes `MODULE Ident`, looks up the module with `decl_lookupModule`, enters its scope, parses optional priority, imports, and a `Block`, validates the closing identifier with `checkEndName`, leaves scope, marks enum completion, and requires the final period.
- `ImplementationModule` consumes `IMPLEMENTATION MODULE Ident`, looks up the implementation module with `decl_lookupImp`, enters both the corresponding definition scope and implementation scope, then parses optional priority, imports, block, closing identifier, two scope exits, enum completion, and final period.
- Error recovery centers on `Expect`: matching tokens advance with `mcLexBuf_getToken`; missing tokens call `MissingToken`; every path then calls `SyntaxCheck` against the supplied stop set. `Pass1` is defined false, so the optional `PeepToken` insertion after successful matches is compiled but normally inactive.
- `SyntaxError` emits a found-token message through `DescribeError`, then skips tokens with `mcLexBuf_getToken` until the current token is in the combined stop set. It has no visible EOF-specific hard stop beyond whatever stop sets callers include.
- `MissingToken` reports a missing token and inserts it into the lex buffer for punctuation/keywords, but deliberately does not insert synthetic identifiers, integers, reals, or strings. `CheckAndInsert` can insert and rewind common delimiter tokens when `PeepToken` is active.
- Expression parsing is conventional precedence descent: relation wraps simple expression; simple expression handles unary plus/minus and `+`, `-`, `OR`; terms handle `*`, `/`, `DIV`, `MOD`, `REM`, `AND`, `&`; factors handle literals, constructors/designators/function calls, parentheses, `NOT`, and attributes.
- Type parsing routes simple/definition-simple types, arrays, records, sets, pointers, and procedure types through `Type`. Record parsing accepts default attributes, field lists, variant records, field pragmas, and nested field-list sequences.
- Statement parsing is optional at the top level and dispatches by token to assignment/procedure calls, `IF`, `CASE`, loop statements whose implementations continue after this chunk, `WITH`, `ASM`, `EXIT`, `RETURN`, and `RETRY`. Visible statement-sequence, if, and case parsers use semicolon-separated optional statements and explicit `END` recovery.

## Dependencies

- Lexical state and token movement come from `GmcLexBuf.h`: `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_getToken`, `mcLexBuf_getTokenNo`, `mcLexBuf_insertToken`, and `mcLexBuf_insertTokenAndRewind`.
- Token names and enum values come from `GmcReserved.h`; generated bit arithmetic depends on the ordering and range partitioning of `mcReserved_toktype`.
- Error reporting uses `GmcError.h` (`mcError_errorStringAt`) and dynamic string construction from `GDynamicStrings.h`.
- Identifier keys use `GnameKey.h` (`nameKey_Name`, `nameKey_makekey`).
- Semantic side effects use `Gdecl.h`: visible calls include `decl_lookupModule`, `decl_lookupImp`, `decl_lookupDef`, `decl_lookupSym`, `decl_enterScope`, `decl_leaveScope`, `decl_setEnumsComplete`, `decl_getSymName`, `decl_getCurrentModule`, `decl_addImportedModule`, `decl_makeEnum`, and `decl_makeEnumField`.
- Debug-only messages use `GmcPrintf.h`, but `Debugging` is defined false in this generated file.
- The implementation includes GCC `config.h` and `system.h`, plus C/C++ interop definitions for `PROC`, `TRUE`, `FALSE`, and `NULL`.

## Risks and Invariants

- The file is generated from `mc-2.bnf`; manual edits are likely to be overwritten and may diverge from the grammar comments at the top of each production.
- Stop-set correctness is critical. A missing token in a caller's augmented stop set can cause cascading recovery skips; an overly broad stop set can hide malformed input and continue in the wrong grammar context.
- Bit shifts use `1 << (token - base)` into unsigned int stop sets. The code relies on each token partition containing no more than the available bit width and on no token being tested against the wrong partition.
- `Ident` stores `curident` before `Expect(identtok)`. If the current token is not an identifier, it still calls `nameKey_makekey(mcLexBuf_currentstring)` before missing-token handling, so downstream semantic actions must tolerate recovery-driven stale or synthetic identifier state.
- `ErrorArray` and `checkEndName` copy unbounded generated string arguments into stack arrays sized by `_high + 1`. The generated calls pass literal lengths, so this is safe only if those lengths stay consistent.
- `SyntaxError` loops until a stop token is reached. If callers omit EOF from a stop set in an unexpected end-of-input scenario, recovery behavior depends on how `mcLexBuf_getToken` behaves at EOF.
- `registerImport` does not validate `decl_lookupDef(ident)` before adding the imported module to the current module. Error handling for missing definition modules is presumably in `decl` or later semantic passes.
- Module scope balancing is manual. `ImplementationModule` enters two scopes and leaves two; any future early-exit path or semantic error path would need to preserve this invariant.
- The visible parser accepts many grammar forms without AST construction in this pass. Comments show older or generated semantic hooks for literals are disabled, so later passes or other generated files must perform detailed semantic validation.
- `Factor` allows `NOT ConstAttribute` only inside the `NOT` branch, while `ConstFactor` allows `ConstAttribute` directly. This distinction appears intentional but is a grammar maintenance trap.

## Unresolved Cross-Chunk References

- The chunk stops after `CaseLabels`; `WhileStatement`, `RepeatStatement`, `ForStatement`, `LoopStatement`, `WithStatement`, procedure declarations/headings/blocks, block declarations, formal parameters, module declarations/import/export handling, definition modules, definition declarations, asm parsing, `mcp2_CompilationUnit`, and module init/fini are implemented after line 6064.
- `Block`, `Priority`, `Import`, `DefinitionModule`, `DefSimpleType`, `FormalType`, `AsmStatement`, and several statement parsers are called or selected in this chunk but defined later.
- `DefQualident`, `DefOptSubrange`, `DefTypeEquiv`, `DefEnumeration`, `DefType`, `DefTypeDeclaration`, `DefConstantDeclaration`, and `Definition` are declared and grammar-commented here; their implementation is needed to understand how `typeDes` and `typeExp` are fully maintained.
- `mcp2_CompilationUnit` is declared but not visible, so final initialization of `WasNoError`, first-token loading, top-level stop sets, and return-value semantics are unresolved.
- External behavior of `decl_*`, `mcLexBuf_*`, `mcReserved_*`, `DynamicStrings_*`, and `mcError_*` is not defined in this source chunk and must be researched in their respective generated/runtime files.
