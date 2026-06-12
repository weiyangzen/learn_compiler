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
