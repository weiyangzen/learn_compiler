# Research: sources/gcc/gcc/m2/mc-boot/Gmcp5.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2a064cbcf226_0001: lines 1-6640
- chunk_60bbe8ba841b_0002: lines 6641-8577

## Synthesized Findings

### chunk_2a064cbcf226_0001 lines 1-6640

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


### chunk_60bbe8ba841b_0002 lines 6641-8577

# Chunk Research: chunk_60bbe8ba841b_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp5.cc`
Line range: 6641-8577

## Scope and Role

This chunk is the final large parser segment of generated/bootstrapped GCC Modula-2 parser code. It contains recursive-descent parsing routines for:

- The end of `CASE` statement parsing and case labels.
- Loop, `WITH`, procedure, block, module, import/export, definition-module, type, formal-parameter, and inline-assembly grammar productions.
- The exported compilation entry point `mcp5_CompilationUnit`.
- Empty module init/fini hooks `_M2_mcp5_init` and `_M2_mcp5_fini`.

Line 6641 begins inside `CaseStatement`, whose declaration and setup start before this chunk. This chunk owns the remaining `CaseStatement` loop over additional `| Case` alternatives and its final `CaseEndStatement` call, but the full routine must be interpreted with the previous chunk.

## APIs and Entry Points

Public/exported APIs visible in this chunk:

- `extern "C" bool mcp5_CompilationUnit(void)` initializes parser stacks and parser state, calls `FileUnit(...)`, destroys stacks, and returns `WasNoError`.
- `extern "C" void _M2_mcp5_init(...)` and `_M2_mcp5_fini(...)` are no-op module lifecycle hooks.

Static parser routines defined here:

- Case parsing: `CaseEndStatement`, `Case`, `CaseLabelList`, `CaseLabels`.
- Statement parsing: `WhileStatement`, `RepeatStatement`, `ForStatement`, `LoopStatement`, `WithStatement`, `AsmStatement`, `AsmOperands`, `AsmOperandSpec`, `AsmList`, `NamedOperand`, `AsmOperandName`, `AsmElement`, `TrashList`.
- Procedure and block parsing: `ProcedureDeclaration`, `ProcedureIdent`, `DefProcedureIdent`, `DefineBuiltinProcedure`, `ProcedureHeading`, `Builtin`, `DefProcedureHeading`, `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, `InitialBlockBody`, `FinalBlockBody`, `ProcedureBlockBody`, `ProcedureNormalPart`, `NormalPart`, `ExceptionalPart`.
- Declarations and parameters: `Declaration`, `DefFormalParameters`, `AttributeNoReturn`, `AttributeUnused`, `DefMultiFPSection`, `FormalParameters`, `MultiFPSection`, `FPSection`, `DefExtendedFP`, `ExtendedFP`, `VarFPSection`, `NonVarFPSection`, `OptArg`, `DefOptArg`, `FormalType`.
- Module/import/export parsing: `ModuleDeclaration`, `Priority`, `Export`, `FromIdentList`, `FromImport`, `ImportModuleList`, `WithoutFromImport`, `Import`, `DefinitionModule`.
- Qualident/type parsing: `PushQualident`, `OptSubrange`, `TypeEquiv`, `EnumIdentList`, `Enumeration`, `SimpleType`, `Type`, `TypeDeclaration`, `Definition`.

All parser routines use the same signature pattern: three stop-set bitmasks, `mcp5_SetOfStop0`, `mcp5_SetOfStop1`, and `mcp5_SetOfStop2`. They consume `mcLexBuf_currenttoken`, call `Expect(...)` for required terminals, use optional/loop tests for grammar alternatives, and report bad alternatives with `ErrorArray(...)` or semantic `mcMetaError_*` calls.

## Control Flow

The parser is a recursive-descent grammar implementation. Each static function corresponds closely to the grammar comment immediately above it.

Case parsing:

- The chunk starts with the tail of `CaseStatement`: after the first case arm, it loops over `|` tokens and parses another `Case`, then calls `CaseEndStatement`.
- `CaseEndStatement` accepts plain `END` or `ELSE StatementSequence END`. On `ELSE`, it peeks the current case statement node, parses the else body, and attaches it with `decl_putCaseElse`.
- `Case` optionally parses a case-label list followed by `:` and a `StatementSequence`; it attaches the label list and statement body using `decl_putCaseStatement`.
- `CaseLabelList` creates/pushes a case-list node and parses comma-separated `CaseLabels`.
- `CaseLabels` parses a lower constant expression and optional `..` upper expression, then attaches the range with `decl_putCaseRange`.

Statement parsing:

- `WhileStatement` creates a while node, parses `WHILE Expression DO`, records comments around `DO`, parses the body until `END`, attaches expression/body using `decl_putWhile`, then records end comments.
- `RepeatStatement` creates a repeat node, records comments after `REPEAT`, parses a statement body until `UNTIL`, parses the terminating expression, attaches it with `decl_putRepeat`, and records comments after `UNTIL`.
- `ForStatement` creates a for node, parses the control identifier, start expression, end expression, optional `BY ConstExpression`, `DO` body, and final `END`, then calls `decl_putFor`.
- `LoopStatement` parses `LOOP ... END`, pushes the loop onto both statement and loop stacks, increments `loopNo` during the body, attaches the statement sequence via `decl_putLoop`, decrements `loopNo`, pops the loop stack, and asserts the statement-stack top is a loop.
- `WithStatement` parses `WITH Designator DO ... END`, calls `startWith(pop())` after the designator, and calls `endWith()` after the body.
- `AsmStatement` parses a GCC-style `ASM [VOLATILE] (...)` statement and pushes an `"asm"` comment node instead of a richer AST node.
- `AsmOperandSpec`, `AsmList`, `AsmElement`, and `TrashList` parse the optional output/input/clobber sections after the asm template string.

Procedure, block, and exception structure:

- `ProcedureDeclaration` parses a heading, semicolon, procedure block, closing identifier, then leaves the procedure scope.
- `ProcedureHeading` and `DefProcedureHeading` parse implementation and definition procedure headers. Implementation headings support `DefineBuiltinProcedure`; definition headings support `Builtin`.
- `ProcedureIdent` resolves `curproc`, enters its scope, and associates the last lexer comment with the procedure. `DefProcedureIdent` only resolves `curproc`.
- `ProcedureBlock` parses local declarations, optional `BEGIN ProcedureBlockBody`, and final `END`.
- `Block` parses module declarations followed by optional initial and final blocks, then `END`.
- `InitialBlock` and `FinalBlock` are optional wrappers around `BEGIN` and `FINALLY`.
- `InitialBlockBody`/`FinalBlockBody` parse a normal part, attach it to `curmodule` via `decl_putBegin` or `decl_putFinally`, and optionally parse `EXCEPT ExceptionalPart`.
- `ProcedureBlockBody` parses a procedure normal part plus optional exception part. `ProcedureNormalPart` attaches its statement sequence to `curproc`.

Declaration and formal-parameter parsing:

- `Declaration` dispatches on `CONST`, `TYPE`, `VAR`, nested `PROCEDURE`, or nested `MODULE`.
- `Definition` is the definition-module equivalent and dispatches on `CONST`, `TYPE`, `VAR`, or a definition procedure heading.
- `FormalParameters` and `DefFormalParameters` enter the procedure parameter context, parse optional multi-section parameter lists, leave the parameter context, and parse an optional return type.
- `MultiFPSection`/`DefMultiFPSection` select extended formal parameters (`[...]` optional argument or `...`) or regular `FPSection` chains separated by semicolons.
- `VarFPSection` and `NonVarFPSection` parse identifier lists, formal type, and optional directive attributes.
- `OptArg` permits an optional default constant expression; `DefOptArg` requires a default constant expression.
- `FormalType` handles zero or more `ARRAY OF` prefixes before a qualified identifier.

Module/import/export/definition-module parsing:

- `ModuleDeclaration` parses `MODULE Ident [Priority] ;`, imports, optional exports, a full `Block`, and the closing identifier.
- `Priority` parses a bracketed constant expression.
- `Export` supports `EXPORT QUALIFIED ...`, `EXPORT UNQUALIFIED ...`, or a plain identifier list.
- `Import` dispatches to `FromImport` for `FROM M IMPORT ... ;` or `WithoutFromImport` for `IMPORT ... ;`.
- `DefinitionModule` parses `DEFINITION MODULE [FOR string] Ident ;`, resolves and enters the definition module scope, parses imports/exports/definitions, validates the final name with `checkEndName`, and leaves scope.

Type parsing:

- `PushQualident` resolves a visible symbol, optionally consumes a dotted component, and replaces the stack top with either a definition-module member or a record component reference.
- `TypeEquiv`, `SimpleType`, and `Type` dispatch among qualified type aliases/subranges, enumerations, arrays, records, sets, pointers, and procedure types.
- `TypeDeclaration` loops over type identifiers, accepting either forward/incomplete `Ident ;` or `Ident = Type Alignment ;`.

Compilation unit:

- `mcp5_CompilationUnit` creates four stacks (`stk`, `withStk`, `stmtStk`, `loopStk`), resets `loopNo` and `WasNoError`, parses the top-level unit with EOF as the stop token, kills the stacks, and returns the parse-success flag.

## State and Data Dependencies

Global/parser state used or mutated:

- `mcLexBuf_currenttoken` drives all grammar decisions.
- `curident`, `curproc`, `curmodule`, and `qualid` hold semantic objects for the current identifier, procedure, module, and qualified identifier.
- `stk`, `stmtStk`, `withStk`, and `loopStk` are initialized and destroyed by `mcp5_CompilationUnit`; parser routines manipulate them through `push`, `pop`, `peep`, `pushStmt`, `popStmt`, `peepStmt`, `pushLoop`, and `popLoop`.
- `loopNo` is incremented/decremented around `LOOP` bodies and presumably validates `EXIT` handling elsewhere.
- `WasNoError` is reset before parsing and returned after parsing.

AST/symbol dependencies:

- Node construction and mutation are delegated to `decl_*` helpers such as `decl_makeCase`, `decl_putCaseStatement`, `decl_makeWhile`, `decl_putWhile`, `decl_makeRepeat`, `decl_putRepeat`, `decl_makeFor`, `decl_putFor`, `decl_makeLoop`, `decl_putLoop`, `decl_putBegin`, `decl_putFinally`, `decl_lookupSym`, `decl_lookupDef`, `decl_enterScope`, `decl_leaveScope`, `decl_paramEnter`, `decl_paramLeave`, `decl_lookupInScope`, `decl_makeComponentRef`, and type helpers like `decl_skipType` and `decl_getType`.
- Comment preservation depends on `mcLexBuf_getBodyComment`, `mcLexBuf_getAfterComment`, `mcLexBuf_lastcomment`, `decl_makeCommentS`, `decl_addWhileDoComment`, `decl_addWhileEndComment`, `decl_addRepeatComment`, `decl_addUntilComment`, and `mcComment_setProcedureComment`.
- Semantic diagnostics depend on `mcMetaError_metaError1`, `mcMetaError_metaError2`, `ErrorArray`, and `checkEndName`.

Grammar dependencies declared but defined outside this chunk include `StatementSequence`, `Expression`, `ConstExpression`, `ConstExpressionNop`, `Ident`, `IdentList`, `Qualident`, `Designator`, `VariableDeclaration`, `ConstantDeclaration`, `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `SubrangeType`, `Alignment`, `FormalReturn`, and `FileUnit`.

## Risks and Edge Cases

- The code is generated and encoded with large stop-set bit expressions. Manual edits are risky because small bitmask mistakes can alter parser recovery behavior across many productions.
- Many routines rely on stack discipline rather than local ownership. For example, `Case`, `WhileStatement`, `RepeatStatement`, `ForStatement`, and block-body routines assume prior parser calls pushed exactly the expected expression or statement nodes.
- `LoopStatement` mutates both `loopNo` and `loopStk`; a parse error or unexpected control path before the decrement/pop could leave loop state inconsistent unless the shared `Expect`/recovery machinery guarantees continued structured execution.
- `ProcedureDeclaration`, `ProcedureIdent`, `DefinitionModule`, and parameter parsing enter/leave scopes. If a nested parse recovers incorrectly, scope balance may be affected.
- `PushQualident` can call semantic errors and still continue. If `qualid` remains `NULL`, subsequent `decl_isDef`, `decl_getType`, or `decl_lookupInScope` behavior depends on guards and helper tolerance outside this chunk.
- `AsmStatement` constructs only a comment node labeled `"asm"` while parsing operands. Any semantic representation of asm operands is not visible here, so operand parsing may exist primarily for syntax validation and expression side effects.
- Attribute parsers `AttributeNoReturn` and `AttributeUnused` accept any identifier between directive delimiters; enforcement of specific directive names is not visible in this chunk.
- `mcp5_CompilationUnit` always kills stacks after `FileUnit`; this is straightforward for normal returns, but any non-local exit or fatal diagnostic path in helpers would bypass cleanup unless handled elsewhere.

## Unresolved Cross-Chunk References

- `CaseStatement` begins before line 6641. Its initial case-node creation and expression parsing are in the previous chunk.
- `FileUnit` is the top-level parser called by `mcp5_CompilationUnit` but is not defined in this chunk.
- Lexical token definitions (`mcReserved_*`) and stop-set typedefs are defined elsewhere.
- Error recovery behavior for `Expect`, `ErrorArray`, and `WasNoError` mutation is outside this chunk.
- Stack helper implementations and invariants (`push`, `pop`, `replace`, `pushStmt`, `popStmt`, `peepStmt`, `pushLoop`, `popLoop`) are outside this chunk.
- Most type/declaration subparsers used by `Type`, `Declaration`, and formal parameters are either earlier or in other chunks: `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `SubrangeType`, `FormalReturn`, `Alignment`, `VariableDeclaration`, and `ConstantDeclaration`.
- Semantic helper details for symbol lookup, scope management, comments, and AST node creation live in the `decl_*`, `mcLexBuf_*`, `mcComment_*`, and `mcMetaError_*` modules outside this chunk.

