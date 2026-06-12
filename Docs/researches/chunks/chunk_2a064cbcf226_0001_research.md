# Chunk Research: chunk_2a064cbcf226_0001

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp5.cc`  
Line range: 1-6640

## Scope

This chunk covers the generated GNU Modula-2 `mcp5` parser from the file header through the first part of `CaseStatement`. It includes all local state declarations, all static parser prototypes, stack and error helpers, token expectation and recovery logic, top-level module parsing, constant expressions, type syntax, designators, runtime expressions, constructors, calls, basic statements, statement sequences, and complete `IfStatement` handling.

The range ends at line 6640 inside the `CaseStatement` implementation, after the loop has consumed a `|` token but before the repeated `Case` call, loop close, and `CaseEndStatement` call are in range. Many prototypes for later grammar productions are present in this chunk, but their implementations continue after this chunk.

## Public Entry Point and File-Level State

The only exported API declared in this range is:

- `extern "C" bool mcp5_CompilationUnit(void)`, the parser entry point implemented after this chunk.

Everything else in the chunk is `static` parser machinery. File-level parser state includes:

- `WasNoError`, which records parse error state and is cleared by `ErrorString`.
- `curstring` and `curident`, populated by `string` and `Ident` from `mcLexBuf_currentstring`.
- `curproc`, `frommodule`, `qualid`, `typeDes`, `typeExp`, and `curmodule`, used as current semantic handles during procedure, import, qualifier, type, expression, and module parsing.
- `loopNo`, `loopStk`, `stmtStk`, `withStk`, and `stk`, which track loop nesting, statement AST construction, `WITH` designator scopes, and expression/type node construction.

The stop-set types `mcp5_SetOfStop0`, `mcp5_SetOfStop1`, and `mcp5_SetOfStop2` are unsigned integer bitsets. Token ranges are split around `mcReserved_eoftok`, `mcReserved_arraytok`, and `mcReserved_recordtok`, and most parser calls OR additional expected-token bits into the active stop sets.

## Dependencies

This generated parser depends heavily on other Modula-2 compiler runtime modules:

- `GmcLexBuf.h` supplies `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_getToken`, comment accessors, token numbers, and lexical state.
- `GmcReserved.h` supplies token enum values such as `mcReserved_identtok`, `mcReserved_moduletok`, and punctuation/operator tokens.
- `Gdecl.h` supplies almost all semantic AST and symbol-table APIs: module lookups, scopes, declaration nodes, type queries, expression constructors, statement constructors, import/export operations, comments, and assertions.
- `GmcStack.h` backs expression, statement, loop, and `WITH` stacks through untyped `void *` storage.
- `GDynamicStrings.h`, `GmcError.h`, and `GmcMetaError.h` build and emit syntax and semantic diagnostics.
- `GnameKey.h` interns identifier/string spellings.
- `GmcDebug.h` supplies generated invariant checks.
- `GmcPrintf.h` is only used by the local `followNode` debug helper.

The source is generated from `mc-5.bnf`; manual changes would be overwritten by regeneration.

## Stack, Scope, and Lookup Helpers

`push`, `pop`, `replace`, `peep`, and `depth` wrap `stk` for expression/type nodes. `pushStmt`, `popStmt`, and `peepStmt` do the same for `stmtStk`; `pushLoop`, `popLoop`, and `peepLoop` wrap `loopStk`. The `peep` helpers pop and immediately push the same node, so the stack API must preserve identity and ordering.

`startWith`, `endWith`, and `lookupWithSym` implement Modula-2 `WITH` lookup. `lookupWithSym` scans `withStk` from top to bottom, finds a field inside the skipped type of a stacked designator, duplicates the base expression with `decl_dupExpr`, and returns a `decl_makeComponentRef`; otherwise it falls back to `decl_lookupSym`.

`isQualident` treats definition modules as qualified identifiers and also accepts values whose skipped type is a record. `PushQualident` later uses that rule for either module-qualified lookup or record-field selection.

`importInto` imports an exported symbol from a definition module into the current definition/module/implementation node and reports missing exports or name clashes with `mcMetaError_metaError2`. The comment says enumeration fields may be imported too, but this implementation only shows `decl_lookupExported` and `decl_import`; any enum-field expansion, if present, is hidden inside `decl_import` or outside this chunk.

`checkEndName` compares closing module names to `decl_getSymName(module)` and reports inconsistent endings.

## Error Recovery and Token Flow

`ErrorString` emits an error at `mcLexBuf_getTokenNo()` and clears `WasNoError`. `ErrorArray` converts generated bounded C string arguments into `DynamicStrings_String`.

`DescribeStop` builds user-facing expected-token text from the three stop-set bitsets. It enumerates reserved words, identifiers, literals, directives, and punctuation. If no stop token has a printable name, it returns a generic syntax error; if one token is expected, it returns a missing-token form; otherwise it returns an "expecting one of" form.

`DescribeError` describes the current token with a large generated switch and calls `ErrorString`.

`SyntaxError` reports the current token, then repeatedly calls `mcLexBuf_getToken()` until EOF or a token in the stop set is reached. `SyntaxCheck` invokes it when the current token is outside the active stop set.

`WarnMissingToken` and `MissingToken` create diagnostics for inferred missing tokens. `CheckAndInsert` and `PeepToken` implement limited insertion recovery for commonly omitted separators/closers such as `;`, `]`, `)`, `}`, `.`, `OF`, `END`, and `,`. `Expect` consumes the requested token, optionally peeps for insertions when `Pass1` is enabled, then always performs `SyntaxCheck`.

`Pass1` is defined as `false` in this generated file, so the insertion peep path is compiled but inactive for this build.

## Lexical Leaf Routines

`Ident`, `string`, `Integer`, and `Real` are the leaf token readers:

- `Ident` interns the current string into `curident` before expecting `identtok`.
- `string` interns into `curstring`.
- `Integer` and `Real` push literal nodes from `decl_makeLiteralInt` and `decl_makeLiteralReal`.

`ConstInteger` and `ConstReal` parse numeric literals but immediately pop their nodes, which matches constant-expression grammar actions that advance over a literal without building an expression tree in those specific contexts.

## Top-Level Modules

`FileUnit` dispatches among `DefinitionModule` and `ImplementationOrProgramModule`.

`ProgramModule` parses `MODULE Ident`, looks up the program module with `decl_lookupModule`, attaches leading body comments, enters its scope, resets constant-expression position state, optionally parses priority, imports, the module block, and the closing identifier, validates the name, leaves scope, and consumes the final period.

`ImplementationModule` parses `IMPLEMENTATION MODULE Ident`, uses `decl_lookupImp`, enters both the matching definition-module scope and the implementation scope, then follows the same priority/import/block/end-name flow before leaving two scopes.

`ImplementationOrProgramModule` chooses between those two by current token.

`DefinitionModule` is only prototyped in this range and referenced by `FileUnit`; its implementation is outside this chunk.

## Constant Expressions and Constructors

The constant-expression grammar is implemented through `ConstExpressionNop`, `ConstExpression`, `SimpleConstExpr`, `UnaryOrConstTerm`, `ConstTerm`, `ConstFactor`, `Relation`, `AddOperator`, and `MulOperator`.

`ConstExpressionNop` fetches `decl_getNextConstExp()` but does not push it. `ConstExpression` pushes that node before parsing. Both parse an optional relation after a simple constant expression. Unlike runtime `Expression`, these constant expression routines mostly consume grammar without consistently building binary/unary AST nodes, except `NotConstFactor`, which pushes a `decl_makeUnaryTok(nottok, pop())`.

`ConstSetOrQualidentOrFunction` parses either a qualified identifier optionally followed by a constant constructor or constant actual parameters, or a bare constructor. In this chunk it is syntactic; the semantic construction is limited compared with runtime constructors.

`ConstConstructor`, `ConstArraySetRecordValue`, `ConstComponentValue`, and `ConstComponentElement` parse `{ ... }`, comma-separated components, optional ranges, and optional `BY` expressions.

`ConstAttribute` and `ConstAttributeExpression` parse GCC-style `__ATTRIBUTE__ __BUILTIN__ ((...))` constant attribute expressions. The attribute payload is syntactic here: either a single identifier or `< Qualident, Ident >`.

## Type Syntax

The chunk implements type productions through records and formal procedure types:

- `ByteAlignment`, `AlignmentExpression`, `OptAlignmentExpression`, and `Alignment` consume generated directive/alignment forms. Several directive bodies are empty placeholders.
- `SubrangeType` parses `[ ConstExpressionNop .. ConstExpressionNop ]`.
- `ArrayType` parses `ARRAY SimpleType {, SimpleType} OF Type`.
- `RecordType`, `FieldListSequence`, `FieldListStatement`, `FieldList`, `CaseTag`, `TagIdent`, `Varient`, `VarientCaseLabelList`, and `VarientCaseLabels` parse records, ordinary fields, and variant records.
- `SetType`, `PointerType`, `ProcedureType`, `FormalTypeList`, `FormalReturn`, `OptReturnType`, `ProcedureParameters`, and `ProcedureParameter` parse set, pointer, and procedure type syntax.
- `VarIdent`, `VarIdentList`, and `VariableDeclaration` parse variable names with optional bracketed constant expressions, type annotations, and alignment.

Most semantic construction for declarations and type nodes is not visible in these implementations; many routines consume the grammar and leave actual declaration/type construction to helpers or later chunks. `pushNunbounded` and `makeIndexedArray` are helper exceptions: they construct unbounded and indexed `decl_makeArray` nodes from stack contents.

## Designators and Runtime Expressions

`Designator` starts with `PushQualident` and consumes repeated `SubDesignator` suffixes. `PushQualident` looks up the first identifier through `lookupWithSym`, pushes it, reports invisible symbols, and optionally resolves one `.` component either as a definition-module lookup or a record field reference.

`SubDesignator` handles:

- `. Ident` field selection on record-typed expressions with `decl_makeComponentRef`.
- `[ ArrayExpList ]` indexing on array-typed expressions with `decl_makeArrayRef`.
- `SubPointer` pointer dereference and pointer-field access.

It checks `n == NULL` before using the current expression, but `SubPointer` does not repeat that null check before `decl_getType(n)`. The caller normally prevents null input, but error recovery can make this path fragile.

`ArrayExpList` and `ExpList` build `decl_makeExpList` nodes and append expressions with `decl_putExpList`.

Runtime `Expression`, `SimpleExpression`, `UnaryOrTerm`, and `Term` build expression trees by capturing the operator token before consuming it and then pushing `decl_makeBinaryTok` or `decl_makeUnaryTok`. `Factor` accepts numeric literals, string literals, constructors/designators/functions, parenthesized expressions, and `NOT` factors or attributes.

`PushString` wraps parsed strings in `decl_makeString`. `Constructor`, `ArraySetRecordValue`, `ComponentValue`, and `ComponentElement` build set constructor values using `decl_makeSetValue`, `decl_includeSetValue`, and `decl_putSetValue`. Ranges and `BY` in runtime constructors emit implementation restriction errors.

`SetOrDesignatorOrFunction` distinguishes qualified identifiers followed by constructors, simple designator suffixes, and optional actual parameters. Function calls are represented with `decl_makeFuncCall`; constructor use with a leading type/designator is represented with `decl_putSetValue`.

`ActualParameters` always creates and pushes an expression-list node, even for empty `()`.

## Statements Implemented in This Chunk

`ExitStatement` checks `loopNo`. Outside a loop it reports an error; inside a loop it pushes `decl_makeExit(peepLoop(), loopNo)`.

`ReturnStatement` creates `decl_makeReturn`, optionally parses an expression and stores it with `decl_putReturn`, then attaches body/after comments and asserts the node kind.

`Statement` dispatches on the current token to assignment/procedure call, `IF`, `CASE`, `WHILE`, `REPEAT`, `LOOP`, `FOR`, `WITH`, `ASM`, `EXIT`, `RETURN`, or `RETRY`. Several dispatched implementations are only declared in this chunk and implemented later. If no statement starts, it pushes `NULL`, allowing empty statements inside `StatementSequence`.

`RetryStatement` represents `RETRY` as a comment node with text `"retry"`.

`AssignmentOrProcedureCall` parses a `Designator`, then chooses among assignment (`:= Expression`), call with actual parameters, or call without parameters. It pushes a statement node and attaches comments.

`StatementSequence` creates a `decl_makeStatementSequence`, parses one statement, then parses semicolon-prefixed additional statements. Empty statements become `NULL` entries via `Statement`.

`IfStatement` is complete in this range. It parses `IF Expression THEN StatementSequence`, captures body/after comments around the condition and `THEN`, builds `decl_makeIf`, adds comments, folds repeated `ELSIF` clauses with `decl_makeElsif`, optionally installs an `ELSE` body with `decl_putElse`, consumes `END`, and attaches end comments.

`CaseStatement` starts in this range and creates a case node, parses the controlling expression, stores it with `decl_putCaseExpression`, consumes `OF`, and parses the first `Case`. The chunk ends on the `Expect('|', ...)` call inside the repeated-arm loop. The rest of `CaseStatement`, plus `CaseEndStatement`, `Case`, `CaseLabelList`, and `CaseLabels`, are cross-chunk dependencies.

## Control-Flow Shape

The parser is recursive descent with generated first-set tests. Control flow is mostly:

- Inspect `mcLexBuf_currenttoken`.
- Call `Expect` for fixed tokens.
- Call sub-productions with augmented stop sets.
- Build or mutate `decl_node` state via stack operations.
- Use `while` loops for `{ ... }` grammar repetitions and `if` branches for optional forms.

State transfer is implicit through globals and stacks. For example, `Expression` leaves a node on `stk`, `Statement` leaves a node on `stmtStk`, and `Ident` updates `curident` for subsequent semantic actions.

Error recovery is integrated into every `Expect` through stop-set checks. This means a sub-production may continue after errors with missing or null semantic nodes; many semantic actions assume stack shape is still valid.

## Risks and Edge Cases

- The chunk relies on generated bit shifts such as `1 << (token - base)`. Correctness depends on token enum ranges fitting inside `unsigned int` stop-set partitions.
- `Pass1` is hard-coded false, leaving token insertion recovery mostly dormant even though the code is present.
- `peep`, `peepStmt`, and `peepLoop` mutate stacks by pop-then-push; any stack implementation side effect or underflow changes parser behavior.
- Several local variables are generated but unused (`checkDuplicate` body is empty; many grammar action temporaries are placeholders), so warning policy must tolerate generated code.
- `SubPointer` assumes the top expression is non-null. `SubDesignator` checks that before dispatching, but other paths or recovery-induced stack corruption could still expose null dereferences.
- Constant-expression routines only partially build AST nodes in this chunk. Later semantic code must know which constant parses are purely positional and which leave nodes on `stk`.
- `ExitStatement` uses both `loopNo` and `loopStk`; correctness of nested loops depends on later `LoopStatement` implementation incrementing/decrementing and pushing/popping consistently.
- Runtime constructor range and `BY` syntax are accepted but reported as implementation restrictions, so callers should not infer full Modula-2 constructor semantics from successful parsing alone.
- The requested range ends mid-`CaseStatement`, so a line-limited reader cannot understand case-statement completion without the next chunk.

## Unresolved Cross-Chunk References

Declared but not implemented within lines 1-6640, or only partially implemented here:

- Parser entry/lifecycle: `mcp5_CompilationUnit`.
- Completed case parsing: tail of `CaseStatement`, `CaseEndStatement`, `Case`, `CaseLabelList`, `CaseLabels`.
- Loop and compound statements referenced by `Statement`: `WhileStatement`, `RepeatStatement`, `ForStatement`, `LoopStatement`, `WithStatement`, `AsmStatement`.
- Procedure/module/declaration parsing: `ProcedureDeclaration`, `ProcedureIdent`, `DefProcedureIdent`, `DefineBuiltinProcedure`, `ProcedureHeading`, `Builtin`, `DefProcedureHeading`, `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, `InitialBlockBody`, `FinalBlockBody`, `ProcedureBlockBody`, `ProcedureNormalPart`, `NormalPart`, `ExceptionalPart`, `Declaration`, formal-parameter declarations, `ModuleDeclaration`, `Priority`, `Export`, import-list helpers, `DefinitionModule`, `TypeDeclaration`, and `Definition`.
- Type resolution helpers declared/prototyped here but implemented later: `PushQualident` is implemented in this chunk, but `OptSubrange`, `TypeEquiv`, `EnumIdentList`, `Enumeration`, `SimpleType`, and `Type` are only prototyped in this line range.
- Inline assembly helpers: `AsmOperands`, `AsmOperandSpec`, `AsmList`, `NamedOperand`, `AsmOperandName`, `AsmElement`, and `TrashList`.
- External semantic behavior behind `decl_*`, `mcLexBuf_*`, `mcError_*`, `mcMetaError_*`, `mcStack_*`, and `nameKey_*` is not defined in this file and must be researched in their respective modules.
