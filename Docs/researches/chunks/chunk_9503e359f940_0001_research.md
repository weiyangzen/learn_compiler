# Chunk Research: chunk_9503e359f940_0001

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp4.cc`
Line range: 1-6192

## Scope

This chunk covers the generated GNU Modula-2 `mcp4` parser from file header, includes, parser globals, and forward declarations through the start of `ProcedureBlock`. It contains the public parser entry declaration, local stack and error-recovery helpers, token wrappers, top-level module grammars, constant-expression AST construction, type and declaration grammar, executable statement grammar, and procedure-heading parsing.

The source is generated from `mc-4.bnf`; most functions are recursive-descent productions whose generated comments preserve the grammar and first/stop-set metadata. The chunk ends inside the body of `ProcedureBlock`, so the completion of procedure block parsing, later declaration/formal-parameter/module/type/definition/ASM productions, and the public `mcp4_CompilationUnit` definition are outside this range.

## Main APIs And Entry Points

- `extern "C" bool mcp4_CompilationUnit(void)` is declared near the top but not defined in this chunk. It is the external parse entry point for this module.
- Parser stack helpers `push`, `pop`, `replace`, `peep`, and `depth` wrap `mcStack_*` over the global `stk` and pass `decl_node` values through `void *`.
- Diagnostic and recovery helpers include `ErrorString`, `ErrorArray`, `DescribeStop`, `DescribeError`, `SyntaxError`, `SyntaxCheck`, `WarnMissingToken`, `MissingToken`, `CheckAndInsert`, `InStopSet`, `PeepToken`, and `Expect`.
- Token wrappers `Ident`, `string`, `Integer`, and `Real` convert lexer strings into `nameKey_Name` or literal declaration nodes and then consume the expected token.
- Top-level parse productions in this chunk include `FileUnit`, `ProgramModule`, `ImplementationModule`, and `ImplementationOrProgramModule`.
- Constant-expression construction APIs include `ConstantDeclaration`, `ConstExpression`, `SimpleConstExpr`, `ConstTerm`, `ConstFactor`, `ConstConstructor`, `ConstSetOrQualidentOrFunction`, `ConstActualParameters`, `ConstExpList`, and `ConstAttribute*`.
- Type and data declaration productions include `SubrangeType`, `ArrayType`, `RecordType`, `FieldList*`, `SetType`, `PointerType`, `ProcedureType`, `FormalTypeList`, `ProcedureParameters`, `VariableDeclaration`, and the start of procedure-block handling.
- Statement productions include `Designator`, `Expression`, `AssignmentOrProcedureCall`, `Statement`, `StatementSequence`, `IfStatement`, `CaseStatement`, loops, `WithStatement`, `ExitStatement`, `ReturnStatement`, and `RetryStatement`.
- Procedure-related productions visible here include `ProcedureDeclaration`, `ProcedureIdent`, `DefProcedureIdent`, `DefineBuiltinProcedure`, `ProcedureHeading`, `Builtin`, `DefProcedureHeading`, and the beginning of `ProcedureBlock`.

## Control Flow

Parsing is recursive descent over `mcLexBuf_currenttoken`. Each production receives three bitmask stop sets, widens them with tokens valid at nested boundaries, calls child productions, and then relies on `Expect`/`SyntaxCheck` for recovery. Token set membership is split across three 32-bit masks, using `mcReserved_eoftok`, `mcReserved_arraytok`, and `mcReserved_recordtok` as base offsets.

`Expect` consumes the expected token with `mcLexBuf_getToken`. On mismatch it reports a missing-token diagnostic and may insert synthetic punctuation via `mcLexBuf_insertToken`. With `Pass1` currently defined as `false`, the optional `PeepToken` insertion path after successful consumption is disabled, but the code remains generated. `SyntaxError` reports the current token and skips input until a caller-provided stop token is reached.

Top-level module parsing dispatches from `FileUnit` to either `DefinitionModule` or implementation/program module parsing. `ProgramModule` looks up the module node, enters its scope, resets constant-expression position tracking, parses priority/imports/block/end-name, verifies the closing identifier with `checkEndName`, leaves scope, and consumes the final period. `ImplementationModule` follows the same broad shape but enters both the definition module scope and implementation scope.

Constant expressions build `decl_node` AST fragments on the parser stack. `ConstExpression` pushes `decl_getNextConstExp`, parses a simple expression, optionally wraps a relation with `decl_makeBinaryTok`, then replaces the placeholder with `decl_fixupConstExp`. `SimpleConstExpr` and `ConstTerm` fold left-associative additive and multiplicative chains. Literals, strings, builtins, set constructors, qualified names, and function calls are represented through `decl_makeLiteralInt`, `decl_makeLiteralReal`, `decl_makeString`, `decl_getBuiltinConst`, `decl_makeSetValue`, `decl_putSetValue`, `decl_makeFuncCall`, and expression-list helpers.

Type parsing is mostly syntactic in this chunk. Array, record, set, pointer, and procedure type productions parse their grammar and delegate semantic construction to later or external routines where visible. Two local helpers, `pushNunbounded` and `makeIndexedArray`, can construct unbounded and indexed array nodes from stack entries, although their callers are not visible before line 6192.

Record field parsing supports ordinary field lists, record pragmas inside `<* ... *>`, variant records through `CASE ... OF`, optional tag identifiers, case-label ranges, and `ELSE` field-list sequences. The generated spelling uses `Varient`/`VarientCase*`.

Statement parsing is purely syntactic in this visible range. Expressions outside constant contexts do not construct stack nodes here; they consume tokens and nested constructs. `Statement` dispatches by the leading token and allows an empty statement. `StatementSequence` accepts repeated semicolon-separated statements. `WITH`, `WHILE`, and `FOR` all use `dotok` as the generated token name for `DO`.

Procedure parsing starts with builtin/inline attributes, procedure identifier lookup, scope entry, optional formal parameters, and no-return attributes. `ProcedureDeclaration` parses heading, semicolon, block, trailing identifier, then leaves the procedure scope. `ProcedureBlock` begins by looping over nested declarations, but this chunk stops before that loop body and the rest of the function are complete.

## State And Data

- Global parser flags and context in this chunk: `WasNoError`, `curstring`, `curident`, `curproc`, `typeDes`, `typeExp`, `curmodule`, and parser stack `stk`.
- `curident` and `curstring` are overwritten by `Ident` and `string` from `mcLexBuf_currentstring`.
- `curmodule` is set by `decl_lookupModule` or `decl_lookupImp`; `curproc` is set by `decl_lookupSym` in procedure identifiers.
- Scope state is mutated through `decl_enterScope` and `decl_leaveScope`; implementation modules enter two scopes and leave two scopes.
- Constant/declaration state is mutated through `decl_resetConstExpPos`, `decl_getNextConstExp`, `decl_fixupConstExp`, `decl_putConst`, `decl_putExpList`, `decl_putIdent`, `decl_import`, and set-constructor helpers.
- The lexer token stream can be advanced, rewound, or synthetically edited through `mcLexBuf_getToken`, `mcLexBuf_insertToken`, and `mcLexBuf_insertTokenAndRewind`.
- `WasNoError` is set to `false` by `ErrorString`. The initialization and final return use are outside this chunk.
- `checkDuplicate` is a no-op despite being called after `decl_putIdent`, so duplicate-list diagnostics are not emitted here.

## Dependencies

- Generated parser interface and token definitions from `Gmcp4.h` and `GmcReserved.h`, including `mcReserved_toktype` and all token enum values.
- Lexer buffer API from `GmcLexBuf.h`: `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_getTokenNo`, token consumption, and token insertion/rewind.
- Declaration and semantic node API from `Gdecl.h`: module/procedure lookup, scope entry, constant expression and literal construction, set/expression-list construction, imports, arrays, subranges, builtins, and predicates such as `decl_isConst`, `decl_isExpList`, `decl_isDef`, `decl_isModule`, and `decl_isImp`.
- Name interning from `GnameKey.h`, especially `nameKey_makekey` and `nameKey_NulName`.
- Stack storage from `GmcStack.h`, dynamic string construction from `GDynamicStrings.h`, and diagnostics from `GmcError.h`, `GmcMetaError.h`, `GmcDebug.h`, and `GmcPrintf.h`.
- GNU/GCC bootstrap headers `config.h` and `system.h`, plus generated C++ linkage wrappers and local `PROC`/`TRUE`/`FALSE` compatibility definitions.

## Risks And Invariants

- Stack depth is a central invariant for constant-expression parsing. Several functions assert exact depth changes; malformed grammar edits can leave placeholders or operands on `stk`, causing later semantic corruption.
- `peep` is implemented as `push(pop())`, so it depends on `mcStack_push` returning the pushed value and on a non-empty stack. It is not a passive read in the underlying stack API sense.
- Stop-set arithmetic uses shifts on enum differences. It assumes token enum values stay in the expected three bands; the comments explicitly avoid relational token assumptions except for band checks.
- Error recovery can mutate the token stream by inserting expected tokens. This helps parsing continue but can hide cascaded syntax issues and can make later semantic actions run on synthetic structure.
- `MissingToken` refuses to insert identifiers, integers, reals, and strings, while `PeepToken` inserts only common punctuation/keywords and is disabled by `Pass1 == false`. Recovery behavior therefore depends heavily on the production's stop sets.
- `ErrorArray` copies a generated "unbounded array" string into a stack buffer of `_a_high + 1`; correctness depends on generated length arguments matching the literal including its terminator convention.
- `importInto` asserts the source is a definition module and the target is a definition/module/implementation node. It reports missing exports and name clashes but does not itself update `WasNoError` through `ErrorString`; it uses meta-error diagnostics.
- Several grammar features are parsed but intentionally restricted: constructor ranges and `BY` clauses call `ErrorArray` with implementation restriction messages while still consuming the syntax.
- Procedure and module scope balancing crosses production boundaries. If `ProcedureBlock` or later chunks fail after scope entry, scope cleanup depends on generated control continuing normally.
- Many non-constant expression productions parse syntax without building AST nodes in this chunk; semantic construction likely occurs in other passes or generated parser variants.

## Unresolved Cross-Chunk References

- `ProcedureBlock` begins at line 6188 and is incomplete at line 6192. Its declaration loop, optional `BEGIN` body, final `END`, and all related recovery behavior continue in the next chunk.
- `Block`, `InitialBlock`, `FinalBlock`, `Declaration`, formal-parameter implementation, import/export implementation, definition-module parsing, type declaration semantic construction, ASM statement parsing, `mcp4_CompilationUnit`, and module init/fini are declared or referenced here but defined after this line range.
- `DefinitionModule` is called by `FileUnit`, but its implementation is outside this chunk.
- `PushQualident`, `Type`, `SimpleType`, `FormalParameters`, `DefFormalParameters`, `AttributeNoReturn`, `AttributeUnused`, `Import`, `ModuleDeclaration`, and `AsmStatement` are used before or within this chunk but their implementations start after line 6192.
- `typeDes` and `typeExp` are declared global parser state but are not meaningfully used in the visible lines; their role belongs to later type/definition productions.
- Public parse lifecycle details, including stack allocation, first token acquisition, `WasNoError` initialization, and final success return, are unresolved until the `mcp4_CompilationUnit` definition near the end of the file.
