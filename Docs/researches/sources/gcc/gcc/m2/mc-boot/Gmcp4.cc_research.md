# Research: sources/gcc/gcc/m2/mc-boot/Gmcp4.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9503e359f940_0001: lines 1-6192
- chunk_94a20c54adc0_0002: lines 6193-7718

## Synthesized Findings

### chunk_9503e359f940_0001 lines 1-6192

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


### chunk_94a20c54adc0_0002 lines 6193-7718

# Chunk Research: chunk_94a20c54adc0_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp4.cc`
Line range: 6193-7718

## Scope

This chunk is the final chunk of `Gmcp4.cc`. It begins in the middle of `ProcedureBlock`, after the declaration loop has already started in the previous chunk, and then defines the remaining recursive-descent parser routines through the exported `mcp4_CompilationUnit` entry point and empty module init/fini hooks.

The visible code parses Modula-2 implementation blocks, procedure blocks, initial/final/exceptional statement bodies, implementation and definition declarations, formal parameter lists, local modules/import/export syntax, definition modules, type syntax, inline assembly syntax, and final parser setup/teardown.

## APIs

The chunk exposes these externally visible C-linkage functions:

- `mcp4_CompilationUnit()` initializes the parser stack, resets `WasNoError`, parses a complete `FileUnit` with EOF as the top-level stop token, kills the stack, and returns the parse success flag.
- `_M2_mcp4_init(...)` and `_M2_mcp4_fini(...)` are empty lifecycle hooks with unused GCC attributes.

All other visible routines are `static` parser productions. Important groups are:

- Block productions: tail of `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, `InitialBlockBody`, `FinalBlockBody`, `ProcedureBlockBody`, `NormalPart`, and `ExceptionalPart`.
- Implementation declarations: `Declaration`, `ModuleDeclaration`, `Priority`, `Export`, `FromImport`, `WithoutFromImport`, `Import`, `FromIdentList`, and `ImportModuleList`.
- Formal parameter parsing: `DefFormalParameters`, `FormalParameters`, `DefMultiFPSection`, `MultiFPSection`, `FPSection`, `DefExtendedFP`, `ExtendedFP`, `VarFPSection`, `NonVarFPSection`, `OptArg`, `DefOptArg`, `FormalType`, `AttributeNoReturn`, and `AttributeUnused`.
- Definition-module parsing: `DefinitionModule`, `Definition`, `DefConstantDeclaration`, `DefTypeDeclaration`, `DefType`, `DefSimpleType`, `DefEnumeration`, `DefEnumIdentList`, `DefTypeEquiv`, and `DefQualident`.
- Implementation type parsing: `PushQualident`, `OptSubrange`, `TypeEquiv`, `EnumIdentList`, `Enumeration`, `SimpleType`, `Type`, and `TypeDeclaration`.
- Inline assembly parsing: `AsmStatement`, `AsmOperands`, `AsmOperandSpec`, `AsmList`, `NamedOperand`, `AsmOperandName`, `AsmElement`, and `TrashList`.

Each parser routine takes the generated stop-set triplet `mcp4_SetOfStop0`, `mcp4_SetOfStop1`, and `mcp4_SetOfStop2`, tests `mcLexBuf_currenttoken`, consumes tokens with `Expect`, reports grammar errors with `ErrorArray` or `mcMetaError_metaError1`, and passes augmented stop sets into child productions.

## Control Flow

The parser is a generated recursive-descent implementation. Dispatch is token-driven: every production checks `mcLexBuf_currenttoken` against reserved-token constants such as `mcReserved_consttok`, `mcReserved_identtok`, and `mcReserved_lparatok`; loops model grammar repetition; optional productions are guarded by simple token tests.

`ProcedureBlock` completes a declaration loop inherited from the previous chunk, optionally consumes `BEGIN ProcedureBlockBody`, and requires `END`. `Block` similarly consumes zero or more declarations, then optional initial and final blocks, and then requires `END`. Initial, final, and procedure block bodies all share the same shape: parse a `StatementSequence` via `NormalPart`, then optionally parse `EXCEPT` followed by another `StatementSequence` via `ExceptionalPart`.

`Declaration` selects between implementation `CONST`, `TYPE`, `VAR`, `PROCEDURE`, and nested `MODULE` declarations. The declaration sections loop over identifiers until a non-identifier token is reached, while procedure and module declarations are single productions followed by a semicolon.

Formal parameter parsing enters parameter scope with `decl_paramEnter(curproc)` immediately after `(` and leaves with `decl_paramLeave(curproc)` after `)`, then parses any formal return type. `DefFormalParameters` uses `DefMultiFPSection`, where bracketed optional arguments require a default value, while `FormalParameters` uses `MultiFPSection`, where `OptArg` permits an optional default. Both forms also support variadic `...` and semicolon-recursive parameter sections.

`ModuleDeclaration` consumes `MODULE name [priority];`, loops over imports, optionally parses an export list, parses an implementation `Block`, and then consumes the closing identifier. `DefinitionModule` parses the top-level `DEFINITION MODULE [FOR string] name;`, performs declaration-module semantic setup, loops over imports and definitions, requires `END name.`, checks the end name, and leaves the module scope.

Type parsing appears in both implementation and definition-module variants. `Type` and `DefType` dispatch to simple, array, record, set, pointer, or procedure type productions. Simple types dispatch to type equivalence, enumeration, or subrange. Implementation `PushQualident` pushes resolved symbols onto the parser stack, while `DefQualident` performs lookup without stack push/replace.

Inline assembly parsing expects `ASM [VOLATILE] ( string ... )`. Operand specs are colon-separated sections for outputs, inputs, and clobbers; operand lists permit an optional first element and comma-separated following elements. Each assembly element may have a named operand in brackets, a constraint string, and a parenthesized expression.

The final `mcp4_CompilationUnit` is the root control path visible in this chunk: initialize stack, reset global error state, parse `FileUnit`, free stack, return `WasNoError`.

## State

The parser reads and mutates global parser state rather than carrying an explicit parse object through the call graph.

Visible global state includes:

- `mcLexBuf_currenttoken`, the current lookahead token that drives every branch and loop.
- `WasNoError`, reset at compilation-unit start and returned as the public parse result.
- `stk`, initialized by `mcStack_init`, used by productions such as `PushQualident`, and destroyed by `mcStack_kill`.
- `curproc`, used when entering and leaving parameter parsing.
- `curmodule`, assigned by `decl_lookupDef(curident)` in `DefinitionModule` and then used for comment attachment, scope entry, constant-expression reset, and end-name checking.
- `curident`, populated by `Ident` and consumed by semantic actions such as symbol lookup, module lookup, end-name validation, and diagnostics.
- `typeExp`, assigned during qualified-identifier parsing and checked for definition-module scope validity.

The stop-set parameters are also transient parser state. They encode recovery boundaries and expected follow tokens through bit masks split across three generated enum ranges. Many calls add expected punctuation or statement/declaration starters before descending into child productions.

## Dependencies

This chunk depends on parser infrastructure and grammar productions defined elsewhere in the same generated file:

- Token constants and stop-set typedefs: `mcReserved_*`, `mcp4_SetOfStop0`, `mcp4_SetOfStop1`, and `mcp4_SetOfStop2`.
- Core parsing helpers: `Expect`, `ErrorArray`, `Ident`, `IdentList`, `string`, `FileUnit`, and `StatementSequence`.
- Expression/type/declaration productions referenced but not defined in this chunk, including `ConstExpression`, `Expression`, `ConstantDeclaration`, `VariableDeclaration`, `ProcedureDeclaration`, `DefProcedureHeading`, `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `SubrangeType`, and `Alignment`.
- Semantic declaration helpers from the generated Modula-2 compiler runtime: `decl_paramEnter`, `decl_paramLeave`, `decl_lookupDef`, `decl_addCommentBody`, `decl_enterScope`, `decl_resetConstExpPos`, `decl_leaveScope`, `decl_lookupSym`, `decl_lookupInScope`, and `decl_isDef`.
- Stack helpers and symbol-stack operations: `mcStack_init`, `mcStack_kill`, `push`, and `replace`.
- Diagnostics: `mcMetaError_metaError1`, `ErrorArray`, and `checkEndName`.

The code is generated C++ with C linkage only on module-level exports. It uses GCC-specific constructs such as `__attribute__((unused))` and `__builtin_unreachable`.

## Risks And Edge Cases

The chunk has heavy reliance on generated bit-shift stop sets. Token enum reordering or an out-of-range token value would make expressions like `1 << (mcLexBuf_currenttoken - mcReserved_arraytok)` fragile. The surrounding generator likely guarantees the enum layout, but hand edits would be risky.

Several semantic checks can proceed after error reporting. For example, `PushQualident` calls `decl_isDef(typeExp)` after `typeExp` may have been set to `NULL` and only reported via `mcMetaError_metaError1`. Correctness depends on helper functions tolerating null symbols or on error recovery keeping the parser in a survivable state.

`DefQualident` does not check for `NULL` after the initial `decl_lookupSym(curident)` before testing `decl_isDef(typeExp)` on a qualified name. This mirrors the generated grammar action but leaves null handling to `decl_isDef` or the surrounding semantic layer.

Parameter-scope lifetime is not exception-safe in C++ terms: `decl_paramEnter(curproc)` and `decl_paramLeave(curproc)` are paired by normal control flow. If any helper were changed to throw or longjmp, parameter scope could leak. In the current generated parser style, helpers appear to report errors and continue rather than throw.

`DefinitionModule` enters scope after the module header and leaves scope only after the closing name and period are parsed. Error recovery that skips around `END` or `.` must still leave the routine normally to call `decl_leaveScope`.

The inline assembly grammar accepts empty operand lists around separators because `AsmList` has an optional first element and then comma-driven continuation. This is probably intentional for GCC-style asm constraints, but downstream semantic code must validate impossible or target-specific asm forms elsewhere.

The empty init/fini hooks are public API placeholders. Any user assuming they establish parser state would be wrong; actual per-parse initialization is in `mcp4_CompilationUnit`.

## Unresolved Cross-Chunk References

The chunk starts inside `ProcedureBlock`; the function signature and declaration-loop opening are in the previous chunk at lines 6188-6192. The report therefore only observes the tail behavior of that production.

Most child productions used here are defined earlier in `Gmcp4.cc`, including expressions, statements, procedure headings, constants, variables, records, sets, pointers, procedure types, and alignment. Their semantic side effects are not visible in this chunk.

Top-level grammar selection before `mcp4_CompilationUnit` calls `FileUnit` is outside this range. This chunk shows the exported root call but not how `FileUnit` chooses between definition, implementation, program, or other compilation-unit forms.

There is no following source chunk: line 7718 is the end of `Gmcp4.cc`.

