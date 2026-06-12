# Research: sources/gcc/gcc/m2/mc-boot/Gmcp2.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_521f00e60a48_0001: lines 1-6064
- chunk_279c73d7201b_0002: lines 6065-7638

## Synthesized Findings

### chunk_521f00e60a48_0001 lines 1-6064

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


### chunk_279c73d7201b_0002 lines 6065-7638

# Chunk Research: chunk_279c73d7201b_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp2.cc`
Line range: 6065-7638

## Scope

This chunk covers the tail of `Gmcp2.cc`, a generated recursive-descent parser for GNU Modula-2 bootstrap parsing. The visible code parses structured statements, procedure headings and blocks, module declarations, definition-module syntax, definition-side type declarations, inline assembly operands, and the exported compilation-unit entry point.

All parser routines in this range share the same signature pattern:

```c++
static void RuleName (mcp2_SetOfStop0 stopset0,
                      mcp2_SetOfStop1 stopset1,
                      mcp2_SetOfStop2 stopset2)
```

The three stop-set bitmask parameters are threaded through all grammar calls to support syntax recovery. Dispatch is driven almost entirely by the global `mcLexBuf_currenttoken`, token constants from `mcReserved_*`, `Expect(...)`, and subordinate grammar routines.

## APIs and Grammar Routines

### Statement Forms

- `WhileStatement` at lines 6067-6074 parses `WHILE Expression DO StatementSequence END`.
- `RepeatStatement` at lines 6086-6092 parses `REPEAT StatementSequence UNTIL Expression`.
- `ForStatement` at lines 6105-6121 parses `FOR Ident := Expression TO Expression [BY ConstExpression] DO StatementSequence END`.
- `LoopStatement` at lines 6132-6137 parses `LOOP StatementSequence END`.
- `WithStatement` at lines 6149-6156 parses `WITH Designator DO StatementSequence END`.

These functions are leaf-level statement parsers called from the broader `Statement` dispatcher defined before this chunk. They do not build statement AST nodes in this visible code; their visible behavior is syntax recognition and stop-set propagation.

### Procedure Declarations and Headings

- `ProcedureDeclaration` at lines 6168-6174 parses a full implementation procedure as `ProcedureHeading ; ProcedureBlock Ident`.
- `ProcedureIdent` at lines 6187-6191 consumes an identifier and resolves it with `decl_lookupSym(curident)`, storing the result in global `curproc`.
- `DefineBuiltinProcedure` at lines 6204-6232 parses optional implementation-side markers: either `__ATTRIBUTE__ __BUILTIN__ (( Ident ))` or `__INLINE__`.
- `ProcedureHeading` at lines 6246-6257 parses `PROCEDURE`, optional builtin metadata, the procedure name, enters the procedure scope with `decl_enterScope(curproc)`, then optionally parses `FormalParameters` and a directive-style no-return attribute.
- `Builtin` at lines 6268-6290 parses optional definition-side `__BUILTIN__` or `__INLINE__`.
- `DefProcedureHeading` at lines 6303-6313 parses procedure headings in definition modules. It resolves the procedure with `ProcedureIdent`, optionally parses `DefFormalParameters`, and accepts `AttributeNoReturn`, but unlike `ProcedureHeading` does not visibly call `decl_enterScope`.

### Blocks, Exceptions, and Declarations

- `ProcedureBlock` at lines 6327-6341 parses zero or more nested declarations, an optional `BEGIN ProcedureBlockBody`, required `END`, then calls `decl_leaveScope()`. This balances the `decl_enterScope(curproc)` call in `ProcedureHeading`.
- `Block` at lines 6353-6363 parses module/local block declarations, `InitialBlock`, `FinalBlock`, and final `END`.
- `InitialBlock` at lines 6374-6381 optionally parses `BEGIN InitialBlockBody`.
- `FinalBlock` at lines 6392-6399 optionally parses `FINALLY FinalBlockBody`.
- `InitialBlockBody`, `FinalBlockBody`, and `ProcedureBlockBody` at lines 6410-6456 all parse a `NormalPart` and optional `EXCEPT ExceptionalPart`.
- `NormalPart` and `ExceptionalPart` at lines 6467-6484 are thin wrappers over `StatementSequence`.
- `Declaration` at lines 6499-6550 dispatches implementation declarations: `CONST`, `TYPE`, `VAR`, `ProcedureDeclaration`, or `ModuleDeclaration`, each with semicolon handling.

### Formal Parameters

- `DefFormalParameters` at lines 6562-6571 and `FormalParameters` at lines 6616-6625 parse parenthesized formal parameter lists followed by `FormalReturn`.
- `DefMultiFPSection` at lines 6583-6604 and `MultiFPSection` at lines 6675-6696 dispatch between extended formal parameters and normal `FPSection`, with recursive semicolon-separated continuation.
- `AttributeNoReturn` and `AttributeUnused` at lines 6636-6663 parse a directive bracket token pair containing one identifier. The grammar comments render the directive contents as empty quotes because token names encode the directive delimiters.
- `FPSection` at lines 6708-6724 dispatches to `NonVarFPSection` or `VarFPSection`.
- `DefExtendedFP` and `ExtendedFP` at lines 6735-6778 parse either an optional argument syntax or variadic `...`.
- `VarFPSection` at lines 6790-6800 parses `VAR IdentList : FormalType [AttributeUnused]`.
- `NonVarFPSection` at lines 6811-6820 parses `IdentList : FormalType [AttributeUnused]`.
- `OptArg` at lines 6832-6844 parses implementation-side optional arguments where the default expression is optional.
- `DefOptArg` at lines 6856-6865 parses definition-side optional arguments where `= ConstExpression` is required.
- `FormalType` at lines 6876-6885 parses zero or more `ARRAY OF` prefixes followed by `Qualident`.

### Module, Import, and Export Syntax

- `ModuleDeclaration` at lines 6898-6918 parses nested `MODULE Ident [Priority] ;`, repeated imports, optional export, body `Block`, and trailing identifier.
- `Priority` at lines 6929-6934 parses a bracketed constant expression.
- `Export` at lines 6947-6972 parses `EXPORT`, optional `QUALIFIED` or `UNQUALIFIED`, an `IdentList`, and a semicolon.
- `FromImport` at lines 6983-6990 parses `FROM Ident IMPORT IdentList ;`.
- `ImportModuleList` at lines 7001-7010 parses comma-separated identifiers.
- `WithoutFromImport` at lines 7021-7026 parses `IMPORT ImportModuleList ;`.
- `Import` at lines 7037-7053 dispatches between `FromImport` and `WithoutFromImport`.

### Definition Modules and Definition-Side Types

- `DefinitionModule` at lines 7077-7110 parses `DEFINITION MODULE [FOR string] Ident ;`, sets `curmodule = decl_lookupDef(curident)`, enters the module scope, parses imports, optional export, repeated `Definition` declarations, checks the closing name, leaves scope, and marks enums complete with `decl_setEnumsComplete(curmodule)`.
- `DefQualident` at lines 7134-7152 resolves an identifier with `decl_lookupSym(curident)`, optionally parses `. Ident`, verifies the first component is a definition module with `decl_isDef(typeExp)`, then resolves the second component with `decl_lookupInScope(typeExp, curident)`.
- `DefOptSubrange` at lines 7166-7182 optionally parses a `SubrangeType`. The visible generated code contains an unreachable `else` inside an `if (currenttoken == lsbratok)` block that would otherwise call `decl_putType(typeDes, typeExp)`.
- `DefTypeEquiv` at lines 7193-7197 parses a definition-module type equivalence as `DefQualident DefOptSubrange`.
- `DefEnumIdentList` at lines 7218-7237 creates an enum node with `decl_makeEnum()`, creates fields with `decl_makeEnumField(n, curident)`, and assigns the enum to `typeDes` with `decl_putType(typeDes, n)` when `typeDes` is non-null.
- `DefEnumeration` at lines 7248-7253 wraps the definition enum list in parentheses.
- `DefSimpleType` at lines 7265-7286 dispatches among type equivalence, enumeration, and subrange.
- `DefType` at lines 7299-7335 dispatches among definition simple types, arrays, records, sets, pointers, and procedure types.
- `DefTypeDeclaration` at lines 7349-7374 parses repeated definition type declarations. Each identifier is resolved into global `typeDes`; a bare semicolon is accepted for opaque/incomplete type declarations, while `= DefType Alignment ;` parses a full type definition.
- `DefConstantDeclaration` at lines 7385-7390 parses `Ident = ConstExpression`.
- `Definition` at lines 7404-7448 dispatches definition-module declarations: `CONST`, `TYPE`, `VAR`, and procedure heading declarations.

### Inline Assembly Grammar

- `AsmStatement` at lines 7460-7470 parses `ASM [VOLATILE] ( AsmOperands )`.
- `AsmOperands` at lines 7481-7488 parses the template string and optional operand spec.
- `AsmOperandSpec` at lines 7500-7517 parses up to three colon-separated sections: output operands, input operands, and clobber/trash list.
- `AsmList` at lines 7528-7540 parses an optional first `AsmElement` followed by comma-separated elements. Empty sections are allowed because the first element is optional.
- `NamedOperand` at lines 7551-7556 parses `[ Ident ]`.
- `AsmOperandName` at lines 7567-7573 optionally parses `NamedOperand`.
- `AsmElement` at lines 7585-7592 parses optional operand name, constraint string, parenthesized expression.
- `TrashList` at lines 7603-7615 parses optional string then comma-separated strings.

### Exported Entry Points

- `extern "C" bool mcp2_CompilationUnit(void)` at lines 7623-7630 resets global `WasNoError` to `true`, parses a `FileUnit` with EOF as the top-level stop token, and returns `WasNoError`.
- `extern "C" void _M2_mcp2_init(...)` and `_M2_mcp2_fini(...)` at lines 7632-7638 are empty module lifecycle hooks with unused Modula-2 runtime arguments.

## Control Flow

The parser is a direct recursive-descent implementation of the grammar comments above each function. Most routines:

1. Check or consume the leading token with `Expect(...)`.
2. Parse subordinate grammar rules, extending stop sets with bitwise OR to improve recovery at natural following tokens.
3. Use `if`/`else if` token dispatch for alternatives.
4. Use `while (mcLexBuf_currenttoken == ...)` or bitmask membership checks for repetitions.
5. Report invalid alternatives with `ErrorArray(...)`.

The major visible flow from this chunk is:

- Top-level parser entry `mcp2_CompilationUnit` -> `FileUnit` outside this chunk.
- `FileUnit` may route to definition-module parsing, implementation/program module parsing, or other file unit forms outside this chunk.
- Definition-module parsing in this chunk flows through `DefinitionModule` -> imports/exports -> repeated `Definition` -> `DefConstantDeclaration`, `DefTypeDeclaration`, `DefVariableDeclaration`, or `DefProcedureHeading`.
- Implementation module and nested module parsing flow through `ModuleDeclaration` -> imports/exports -> `Block` -> declarations -> procedure/module/type/var/const parsing.
- Procedure parsing flows through `ProcedureDeclaration` -> `ProcedureHeading` -> scope entry -> optional parameters -> `ProcedureBlock` -> declarations/body -> scope leave.
- Statement parsing from earlier dispatchers can enter the statement routines in this chunk, and inline ASM parsing can re-enter the expression parser via `AsmElement`.

Error recovery is decentralized through each `Expect` call's stop-set arguments. The token bitmask expressions are generated and verbose, but semantically encode FIRST/FOLLOW sets for the next grammar position.

## State and Side Effects

Visible global state touched in this chunk:

- `mcLexBuf_currenttoken`: the current lookahead token, read by every grammar decision.
- `WasNoError`: reset by `mcp2_CompilationUnit`; presumably cleared by error handling routines outside this chunk.
- `curident`: populated by `Ident(...)` outside this chunk and consumed by semantic actions.
- `curproc`: assigned by `ProcedureIdent` from `decl_lookupSym(curident)`.
- `curmodule`: assigned in `DefinitionModule` from `decl_lookupDef(curident)`.
- `typeDes`: assigned in `DefTypeDeclaration` from `decl_lookupSym(curident)` and used by definition type builders.
- `typeExp`: assigned in `DefQualident` and used by `DefOptSubrange`/`DefTypeEquiv`.

Visible semantic side effects:

- Scope entry/exit: `decl_enterScope(curproc)` in `ProcedureHeading`, `decl_leaveScope()` in `ProcedureBlock`, `decl_enterScope(curmodule)` and `decl_leaveScope()` in `DefinitionModule`.
- Definition-module finalization: `checkEndName(curmodule, curident, "definition module", 17)` and `decl_setEnumsComplete(curmodule)`.
- Type construction: `decl_makeEnum`, `decl_makeEnumField`, and `decl_putType` in definition enumeration handling.
- Symbol resolution and validation: `decl_lookupSym`, `decl_lookupDef`, `decl_isDef`, and `decl_lookupInScope`.

Most other routines in this range are syntax-only wrappers and do not visibly build AST nodes or emit code.

## Dependencies

Internal parser dependencies visible or referenced:

- Token/error machinery: `Expect`, `ErrorArray`, token constants under `mcReserved_*`, and `mcLexBuf_currenttoken`.
- Lexeme helpers: `Ident`, `string`, `Integer`, `Real` from earlier declarations/definitions.
- Expression/type helpers from earlier chunks: `Expression`, `ConstExpression`, `SubrangeType`, `TypeDeclaration`, `Type`, `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `Alignment`, `Qualident`, `IdentList`, `VariableDeclaration`, `DefVariableDeclaration`, `FormalReturn`.
- Statement helpers from surrounding code: `StatementSequence`, `Designator`, `AssignmentOrProcedureCall`, earlier statement dispatchers, and `FileUnit`.
- Semantic declaration module: `decl_lookupSym`, `decl_enterScope`, `decl_leaveScope`, `decl_lookupDef`, `decl_setEnumsComplete`, `decl_isDef`, `decl_lookupInScope`, `decl_makeEnum`, `decl_makeEnumField`, `decl_putType`, and the `decl_node` type.
- Module-name checking helper: `checkEndName`.

External integration visible at the tail:

- `mcp2_CompilationUnit` has C linkage and is the likely public API consumed by later compiler bootstrap phases.
- `_M2_mcp2_init` and `_M2_mcp2_fini` use the Modula-2 generated module lifecycle convention but do no work in this file.

## Risks and Edge Cases

- The generated bitmask checks rely on token enum ordering and valid shift ranges. Any change to `mcReserved_toktype` ordering can silently break FIRST/FOLLOW dispatch.
- The parser is heavily global-state-based. Reentrancy and parallel parsing would be unsafe unless the lexer buffer, semantic globals, and error state are made instance-local elsewhere.
- `ProcedureHeading` enters a procedure scope before parsing formal parameters and the body, while `ProcedureBlock` always leaves the scope after consuming `END`. If syntax recovery skips or misorders procedure-block parsing, scope balance depends on the surrounding generated recovery logic.
- `DefProcedureHeading` resolves a procedure symbol but does not visibly enter a scope. This may be intentional for definition-module declarations, but full semantics depend on declaration-module behavior outside this chunk.
- `DefOptSubrange` appears suspicious: when `currenttoken == '['`, it always calls `SubrangeType`, and the generated `else` branch containing `decl_putType(typeDes, typeExp)` is unreachable inside the outer identical condition. If no subrange is present, the function does nothing, so a plain type equivalence may not call `decl_putType` in this visible code. This may be a generator artifact or may be compensated elsewhere, but it is a chunk-local semantic risk.
- `DefQualident` calls `decl_isDef(typeExp)` before checking whether `typeExp` is null. If `decl_lookupSym` can return null for the first component, null-safety depends on `decl_isDef`.
- `DefEnumIdentList` assigns `f = decl_makeEnumField(...)` but never uses `f`. This is probably retained for generated-code fidelity or side effects.
- Inline ASM operand grammar permits empty ASM lists in colon sections. This matches GCC-style asm syntax but may accept constructs whose later semantic validation must reject or normalize.
- The top-level `mcp2_CompilationUnit` only returns `WasNoError`; all parse products and diagnostics are communicated through globals and external semantic modules.

## Unresolved Cross-Chunk References

- The implementations of `Expect`, `SyntaxError`, stop-set recovery, and `WasNoError` mutation are outside this chunk. They determine whether these grammar functions can recover safely after invalid input.
- `FileUnit` is outside this chunk and is the direct caller from `mcp2_CompilationUnit`; whole-file entry behavior cannot be fully described from this chunk alone.
- Earlier chunks define expression, type, declaration, statement-dispatch, and lexer terminal routines used here.
- The declaration/semantic module (`decl_*`) is external to this chunk. The exact AST/symbol-table effects of parsing declarations and types are inferred only from function names and visible calls.
- The behavior of module end-name validation (`checkEndName`) and enum-completion semantics (`decl_setEnumsComplete`) is external.
- How inline ASM parse results are represented is unresolved here; this chunk only validates syntax and calls expression/string parsers.

