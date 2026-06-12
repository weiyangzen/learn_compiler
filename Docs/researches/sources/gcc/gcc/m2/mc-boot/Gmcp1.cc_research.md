# Research: sources/gcc/gcc/m2/mc-boot/Gmcp1.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fc18fd594cb4_0001: lines 1-5918
- chunk_8b031443928c_0002: lines 5919-7274

## Synthesized Findings

### chunk_fc18fd594cb4_0001 lines 1-5918

# Chunk Research: chunk_fc18fd594cb4_0001

Source: `sources/gcc/gcc/m2/mc-boot/Gmcp1.cc`, lines 1-5918.

## Scope

This chunk is the first part of an automatically generated GNU Modula-2 `mc` bootstrap parser source produced from `mcp1`/`mc-1.bnf`. It contains the file preamble, parser-wide state, forward declarations for the whole grammar, and implementations from the parser error-recovery helpers through the beginning of `LoopStatement`. The line range ends inside `LoopStatement`, so that function is only partially visible here.

## APIs and Entry Points

- `extern "C" bool mcp1_CompilationUnit(void)` is declared in this chunk but implemented after the requested range. It is the only public parser entry point visible here.
- Most functions in this chunk are `static` recursive-descent grammar routines with the common signature `(mcp1_SetOfStop0 stopset0, mcp1_SetOfStop1 stopset1, mcp1_SetOfStop2 stopset2)`.
- The generated parser represents token stop sets as three unsigned bitsets:
  - `mcp1_SetOfStop0` for low enum values starting at `mcReserved_eoftok`.
  - `mcp1_SetOfStop1` for the token range starting at `mcReserved_arraytok`.
  - `mcp1_SetOfStop2` for the token range starting at `mcReserved_recordtok`.
- Parser helper APIs implemented here:
  - `ErrorString`, `ErrorArray`
  - `checkEndName`
  - `DescribeStop`, `DescribeError`
  - `SyntaxError`, `SyntaxCheck`
  - `WarnMissingToken`, `MissingToken`
  - `CheckAndInsert`, `InStopSet`, `PeepToken`, `Expect`
  - Token primitives: `Ident`, `string`, `Integer`, `Real`
  - Import helper: `registerImport`

## State

- `WasNoError` is set false by `ErrorString`; its initialization and final consumption are outside this chunk.
- `curident` stores the latest parsed identifier key. `Ident` sets it with `nameKey_makekey(mcLexBuf_currentstring)`.
- `curproc` is declared but not used in the visible implementation range.
- `curmodule` is assigned by `ProgramModule` and `ImplementationModule`, then passed to `checkEndName`.
- Parser position and lexeme state come from `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_getToken()`, `mcLexBuf_insertToken()`, and `mcLexBuf_insertTokenAndRewind()`.
- Symbol-table state is mutated through `decl_*` calls: module/procedure/type/variable lookup and construction, current module imports, and scope entry/exit.

## Dependencies

This chunk includes GCC/bootstrap headers plus generated Modula-2 support headers:

- `GDynamicStrings.h` for constructing diagnostic strings.
- `GmcError.h` for reporting token-positioned errors.
- `GnameKey.h` for identifier interning.
- `GmcPrintf.h` and `GmcDebug.h` for optional debug output.
- `GmcReserved.h` for token enum values.
- `GmcComment.h` and `GmcLexBuf.h` for lexer/token-buffer interfaces.
- `Gdecl.h` for declaration/scope/module symbol APIs.

The implementation relies heavily on enum ordinal layout from `mcReserved_toktype`. Although comments say the range checks are safer than direct token-order comparisons, the generated bit shifts still assume tokens are partitioned into three 32-token groups.

## Control Flow

The parser is generated as a recursive-descent recognizer. Each grammar function consumes expected tokens with `Expect`, passes expanded stop sets to child rules, and lets `SyntaxCheck` recover if the current token is not in the active stop set.

Error recovery works as follows:

- `Expect` consumes the requested token when it matches, then calls `PeepToken` in pass 1.
- On mismatch, `MissingToken` emits a diagnostic for the missing token and inserts most punctuation/keyword tokens into the lexer stream. It does not insert identifiers, integers, reals, or strings.
- `PeepToken` opportunistically inserts common missing delimiters only if they are in the stop set and the stop set does not contain `identtok`.
- `SyntaxError` reports the current unexpected token via `DescribeError`, then skips tokens until one belongs to the supplied stop set.
- `DescribeStop` builds human-readable “missing” or “expecting one of” messages by walking all token bits in the three stop sets.

Top-level module parsing visible here:

- `FileUnit` dispatches to `DefinitionModule` or `ImplementationOrProgramModule`.
- `ProgramModule` parses `MODULE ident`, looks up the program module, enters its scope, parses optional priority, imports, a `Block`, end identifier, validates the end name, leaves scope, and expects `.`.
- `ImplementationModule` parses `IMPLEMENTATION MODULE ident`, looks up the implementation module, enters both the definition-module scope and implementation-module scope, parses optional priority/imports/block/end identifier, validates the end name, leaves both scopes, and expects `.`.
- `ImplementationOrProgramModule` dispatches between implementation and program module forms.

Expression and constant parsing visible here:

- `ConstExpression` and `Expression` both parse a simple expression with optional relation.
- `SimpleConstExpr`/`SimpleExpression`, `ConstTerm`/`Term`, and `ConstFactor`/`Factor` implement precedence for unary `+/-`, additive operators, multiplicative operators, literals, constructors, designators/calls, parentheses, and `NOT`.
- Relation parsing accepts `=`, `#`, `<>`, `<`, `<=`, `>`, `>=`, and `IN`.
- Constructor parsing handles `{ ... }`, component ranges with `..`, and optional `BY`.
- `ConstAttribute` accepts the generated grammar form `__ATTRIBUTE__ __BUILTIN__ ((...))`.
- “Silent” constant-expression variants mirror the non-silent constant-expression parser, with a different attribute grammar for `SilentConstAttributeExpression`.

Type and declaration parsing visible here:

- `TypeDeclaration` consumes an identifier, creates an implementation type with `decl_makeTypeImp(curident)`, then parses `= Type Alignment`.
- `Type` dispatches to simple, array, record, set, pointer, or procedure types.
- `SimpleType` supports qualified identifiers, subranges, and enumerations.
- `ArrayType`, `RecordType`, `SetType`, `PointerType`, and `ProcedureType` parse their respective grammar productions.
- Record handling includes default record attributes, per-field pragmas, field-list sequences, and variant record alternatives.
- Procedure type parsing supports formal type lists, optional return types, `VAR` parameters, `ARRAY` formal types, and variadic `...`.
- `VarIdent` creates variables with `decl_makeVar(curident)` and supports optional bracketed constant expressions. `VariableDeclaration` parses var lists, type, and alignment.

Statement parsing visible here:

- `Designator` and `SubDesignator` parse qualified identifiers plus selector, index, and dereference suffixes.
- `SetOrDesignatorOrFunction` resolves the shared prefix among constructors, designators, and function calls.
- `ActualParameters`, `ExpList`, and `ArrayExpList` parse argument and index expression lists.
- `Statement` dispatches to assignment/procedure call, `IF`, `CASE`, `WHILE`, `REPEAT`, `LOOP`, `FOR`, `WITH`, `ASM`, `EXIT`, `RETURN`, or `RETRY`.
- `StatementSequence` parses semicolon-separated statements, allowing empty statements through optional `Statement`.
- `IfStatement`, `CaseStatement`, `WhileStatement`, `RepeatStatement`, and `ForStatement` are fully visible.
- `LoopStatement` starts at line 5916 and consumes `LOOP`; the body and terminating `END` are outside this chunk.

## Risks and Edge Cases

- The source is generated; manual edits would be fragile and likely overwritten by regenerating from the grammar.
- Error recovery mutates the token stream by inserting tokens. This is useful for continuing a parse, but downstream behavior depends on `mcLexBuf` correctly tracking inserted-token locations and rewind state.
- `DescribeStop` and `DescribeError` duplicate token-to-string knowledge manually. Any change to `mcReserved_toktype` requires regeneration to keep diagnostics correct.
- Bitset expressions use `1 << (token - base)` on unsigned-int stop sets. The visible code tries to split tokens by ordinal range, but invalid or unexpectedly large token values would make shifts unsafe.
- `ErrorArray` and `checkEndName` allocate variable-length stack arrays from `_high` parameters and copy `_high + 1` bytes. This is generated support for unbounded-array style parameters; correctness depends on callers passing accurate bounds.
- Some semantic side effects are mixed into syntax routines, notably `decl_makeTypeImp`, `decl_makeVar`, module lookup/scope entry, and import registration. A syntax recovery path that inserts or skips tokens can still lead to declaration-side effects.
- `ProgramModule` and `ImplementationModule` enter scopes before parsing optional priority/imports/block. If an unrecoverable parser path or long jump exists elsewhere, scope balancing would be at risk; this chunk itself uses structured returns only.

## Unresolved Cross-Chunk References

The following functions are declared or called in this chunk but their implementations are outside lines 1-5918:

- Public lifecycle/entry functions: `mcp1_CompilationUnit`, `_M2_mcp1_init`, `_M2_mcp1_fini`.
- Grammar bodies after the chunk boundary: the remainder of `LoopStatement`, `WithStatement`, `ProcedureDeclaration`, procedure heading/block helpers, declaration-section parsing, import/export/definition-module parsing, inline assembly parsing, and final compilation-unit driver.
- Earlier calls whose implementations appear later than the chunk: `DefinitionModule`, `Priority`, `Import`, `Block`, `ActualParameters`, `WithStatement`, and `AsmStatement`.
- `curproc` is declared in this chunk but its meaningful use appears later, likely in procedure declaration parsing.
- `WasNoError` is set on errors here, but its initial value and return-path use are outside this range.


### chunk_8b031443928c_0002 lines 5919-7274

# Chunk Research: chunk_8b031443928c_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp1.cc`
Line range: 5919-7274

## Scope

This chunk is the tail of the generated GNU Modula-2 pass-1 recursive-descent parser in `Gmcp1.cc`. It starts inside the end of `LoopStatement`, then defines grammar functions for `WITH` statements, procedure declarations and headings, blocks and exception sections, declarations, formal parameter syntax, nested module/import/export syntax, definition modules, definition declarations, inline `ASM` syntax, and finally the exported C entry points for the parser module.

The file header outside this chunk says the source is automatically generated by `mc` from `mc-1.bnf`, so the code is best treated as generated parser output rather than hand-authored parser logic.

## APIs

### Parser Entry And Lifecycle

- `extern "C" bool mcp1_CompilationUnit(void)` at lines 7259-7266 is the only visible public parser entry point in this chunk. It resets `WasNoError` to `true`, invokes `FileUnit` with EOF as the only top-level stop token, and returns `WasNoError`.
- `extern "C" void _M2_mcp1_init(...)` at lines 7268-7270 and `extern "C" void _M2_mcp1_fini(...)` at lines 7272-7274 are module lifecycle hooks with unused runtime arguments and empty bodies.

### Statement And Block Parsers

- `WithStatement` at lines 5933-5940 parses `WITH Designator DO StatementSequence END`.
- Lines 5919-5921 are the closing tail of `LoopStatement`, whose declaration begins before this chunk. The visible tail parses a loop body with `StatementSequence` and consumes `END`.
- `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, `InitialBlockBody`, `FinalBlockBody`, `ProcedureBlockBody`, `NormalPart`, and `ExceptionalPart` at lines 6146-6303 parse nested declarations, optional `BEGIN`, optional `FINALLY`, optional `EXCEPT`, and statement sequences.

### Procedure Declaration And Formal Parameter Parsers

- `ProcedureDeclaration` at lines 5952-5958 parses an implementation/module procedure declaration by combining `ProcedureHeading`, `ProcedureBlock`, and a closing identifier.
- `DefProcedureIdent` at lines 5974-5980 creates a definition-module procedure symbol and attaches comments.
- `ProcedureIdent` at lines 6000-6010 looks up or creates an implementation/module procedure symbol and attaches comments.
- `DefineBuiltinProcedure` at lines 6023-6051 accepts optional `__ATTRIBUTE__ __BUILTIN__ ((Ident))` or `__INLINE__`.
- `ProcedureHeading` at lines 6065-6076 parses an implementation procedure heading, enters the procedure scope, optionally parses implementation formal parameters, and accepts an optional directive-style no-return attribute.
- `Builtin` at lines 6087-6109 accepts optional `__BUILTIN__` or `__INLINE__` for definition headings.
- `DefProcedureHeading` at lines 6122-6132 parses a definition-module procedure heading with definition formal parameters and optional no-return attribute.
- `DefFormalParameters`, `DefMultiFPSection`, `FormalParameters`, `MultiFPSection`, `FPSection`, `DefExtendedFP`, `ExtendedFP`, `VarFPSection`, `NonVarFPSection`, `OptArg`, `DefOptArg`, and `FormalType` at lines 6381-6704 parse formal parameter lists, `VAR` sections, optional arguments, variadic `...`, return types, attribute directives, and array-qualified formal types.
- `AttributeNoReturn` and `AttributeUnused` at lines 6455-6482 consume directive tokens in the generic form `ldirectivetok Ident rdirectivetok`. This chunk does not inspect directive names.

### Declaration, Module, Import, Export, And Definition Parsers

- `Declaration` at lines 6318-6369 dispatches implementation/module declarations: `CONST`, `TYPE`, `VAR`, procedure, or nested module.
- `ModuleDeclaration` at lines 6717-6737 parses nested `MODULE Ident [Priority]; {Import} [Export] Block Ident`.
- `Priority` at lines 6748-6753 parses `[ ConstExpression ]`.
- `Export` at lines 6768-6794 parses `EXPORT QUALIFIED IdentList`, `EXPORT UNQUALIFIED IdentList`, or bare `EXPORT IdentList`, with a semantic side effect for unqualified definition export.
- `FromImport`, `ImportModuleList`, `WithoutFromImport`, and `Import` at lines 6807-6884 parse `FROM module IMPORT ...` and `IMPORT module-list` forms, registering imported modules as either scoped or unscoped.
- `DefinitionModule` at lines 6915-6955 parses an entire `DEFINITION MODULE`, including optional `FOR string`, imports, export, definitions, `END Ident .`, end-name checking, and scope teardown.
- `DefTypeDeclaration`, `ConstantDeclaration`, and `Definition` at lines 6974-7084 parse definition-module type, constant, variable, and procedure definitions.

### Inline Assembly Parsers

- `AsmStatement` at lines 7096-7106 parses `ASM [VOLATILE] (AsmOperands)`.
- `AsmOperands`, `AsmOperandSpec`, `AsmList`, `NamedOperand`, `AsmOperandName`, `AsmElement`, and `TrashList` at lines 7117-7251 parse assembly template strings, output/input operand lists, optional named operands, expression operands, and clobber/trash string lists.

## Control Flow

The control flow follows a generated recursive-descent parser pattern:

- Each grammar production is a `static void` function receiving three stop-set bitmasks, `mcp1_SetOfStop0`, `mcp1_SetOfStop1`, and `mcp1_SetOfStop2`.
- Mandatory tokens are consumed with `Expect(token, augmented_stopset0, augmented_stopset1, augmented_stopset2)`.
- Optional grammar constructs are implemented as `if (mcLexBuf_currenttoken == token)` or bitmask membership tests over token ranges.
- Repeated grammar constructs are implemented as `while` loops that continue while `mcLexBuf_currenttoken` is in the production's first set.
- Ambiguous alternatives are implemented as ordered `if`/`else if` chains, with `ErrorArray` called when no visible alternative matches.
- Stop sets are augmented before recursive calls so error recovery can skip to tokens meaningful to the current grammar context.

Important flows in this chunk:

- `ProcedureDeclaration` calls `ProcedureHeading`, expects a semicolon, parses `ProcedureBlock`, then consumes the trailing identifier. `ProcedureHeading` enters the procedure scope via `decl_enterScope(curproc)`, and `ProcedureBlock` later calls `decl_leaveScope()`, so scope balance crosses these two functions.
- `Block` parses zero or more `Declaration` entries, then an optional `InitialBlock`, an optional `FinalBlock`, and a mandatory `END`.
- `InitialBlockBody`, `FinalBlockBody`, and `ProcedureBlockBody` all share the same shape: parse `NormalPart`, optionally consume `EXCEPT`, and parse `ExceptionalPart`.
- `Declaration` and `Definition` are separate dispatchers. `Declaration` is for implementation/module contexts and calls `TypeDeclaration`, while `Definition` is for definition modules and calls `DefTypeDeclaration`.
- Formal parameter parsing has two related paths. Implementation headings use `FormalParameters` and `MultiFPSection`; definition headings use `DefFormalParameters` and `DefMultiFPSection`. Definition optional arguments require a default expression, while implementation optional arguments permit the default expression to be absent.
- `ModuleDeclaration` parses imports before an optional export clause and then delegates executable/declarative body parsing to `Block`.
- `DefinitionModule` sets a local `c` flag when it sees `FOR string`, then looks up the definition module, optionally marks it as `FOR C`, enters its scope, parses imports/export/definitions, verifies the closing name, and leaves the scope.
- The assembly parser flows from `AsmStatement` to `AsmOperands`, then through up to three colon-separated sections: first operand list, second operand list, and optional clobber string list. Each assembly operand may include an optional bracketed symbolic name followed by a constraint string and an expression in parentheses.
- `mcp1_CompilationUnit` is a simple wrapper around `FileUnit`; all actual top-level grammar dispatch is outside this chunk.

## State

Visible and cross-referenced mutable parser state includes:

- `mcLexBuf_currenttoken`: the central parse cursor inspected by every production in this chunk and advanced indirectly by `Expect`, `Ident`, `string`, and other lower-level parsers.
- `curident`: updated by `Ident` outside this chunk and consumed here by symbol-table actions such as `decl_makeProcedure`, `decl_lookupSym`, `decl_lookupDef`, `registerImport`, `decl_makeType`, and `decl_makeConst`.
- `curproc`: set by `DefProcedureIdent` and `ProcedureIdent`, then used by `ProcedureHeading` to enter the procedure scope.
- `curmodule`: set by `DefinitionModule` from `decl_lookupDef(curident)` and used by `Export`, `checkEndName`, and scope management. It is also a cross-chunk global used by other module parsers.
- `WasNoError`: reset by `mcp1_CompilationUnit` and returned to indicate whether the input was parsed well enough for later passes. Error helpers outside this chunk mutate it to `false`.
- Declaration/scope state managed by `decl_enterScope` and `decl_leaveScope`.
- Imported-module state managed by `registerImport`.
- Symbol-table state managed by `decl_makeProcedure`, `decl_lookupSym`, `decl_makeType`, `decl_makeConst`, `decl_putTypeHidden`, `decl_putTypeOpaque`, `decl_putDefForC`, and `decl_putDefUnqualified`.
- Comment association state managed through `mcComment_setProcedureComment(mcLexBuf_lastcomment, curident)` and `decl_putCommentDefProcedure` or `decl_putCommentModProcedure`.

Local state is minimal:

- `DefinitionModule` uses local `bool c` to remember whether the optional `FOR string` clause was present before calling `decl_putDefForC(curmodule)`.
- `DefTypeDeclaration` and `ConstantDeclaration` store newly created declaration nodes in local `decl_node n`; in `ConstantDeclaration`, `n` is created but not otherwise used in the visible code.

## Dependencies

This chunk depends on parser primitives and grammar functions defined earlier in `Gmcp1.cc`:

- Token/error primitives: `Expect`, `ErrorArray`, `Ident`, `string`, and likely lexer advancement through `mcLexBuf`.
- Expression/type primitives: `ConstExpression`, `Expression`, `Type`, `Alignment`, `TypeDeclaration`, `VariableDeclaration`, `Qualident`, `FormalReturn`, `IdentList`, `Designator`, and `StatementSequence`.
- Top-level parser primitive: `FileUnit`, used by `mcp1_CompilationUnit`.
- End-name validation helper: `checkEndName`.
- Import helper: `registerImport`.

It also depends on external generated/runtime modules included earlier in the file:

- `GmcReserved.h` for `mcReserved_*` token constants and their enum ordering.
- `GmcLexBuf.h` for `mcLexBuf_currenttoken`, `mcLexBuf_lastcomment`, and lexer state.
- `Gdecl.h` for `decl_node`, symbol lookup/creation, scope entry/exit, import registration, and declaration attributes.
- `GmcComment.h` for procedure comment association.
- `GnameKey.h` for the `nameKey_Name` identifier keys used by `curident`.
- `GmcError.h` and `GDynamicStrings.h` indirectly through the error-reporting helpers outside this chunk.

The generated stop-set code assumes token numbers are partitioned into three contiguous bit ranges: below `mcReserved_arraytok`, from `mcReserved_arraytok` to before `mcReserved_recordtok`, and at or above `mcReserved_recordtok`. Many conditions shift by `token - range_base`, so enum layout is a hard dependency.

## Risks

- Scope balance is distributed across functions. `ProcedureHeading` enters `curproc` scope, while `ProcedureBlock` leaves it; edits that let parsing skip `ProcedureBlock` or add early returns would break the scope stack.
- `DefinitionModule` calls `decl_lookupDef(curident)` and then uses `curmodule` without a visible null check. This may be safe by contract, but the contract is outside this chunk.
- `Export` calls `decl_putDefUnqualified(curmodule)` and therefore depends on `curmodule` being set for the current module context. In this chunk, `DefinitionModule` sets it; nested `ModuleDeclaration` does not visibly set it, so the surrounding parser contract must define when `Export` is valid and which module object it targets.
- `DefTypeDeclaration` loops over identifiers and consumes semicolons internally. Its caller `Definition` also loops while the current token is an identifier but does not consume an extra semicolon for `TYPE`, so the internal semicolon handling is essential and easy to misread.
- Definition optional parameters and implementation optional parameters differ: `DefOptArg` requires `= ConstExpression`, while `OptArg` permits it. A grammar change that unifies these paths could accidentally change the definition-module contract.
- The stop-set bitmasks are dense and repetitive. A wrong token in any augmented stop set can degrade error recovery without changing successful parses, which makes regressions hard to catch with only positive parse tests.
- Inline assembly parsing accepts empty operand lists around colon separators through optional `AsmList` behavior. If later semantic passes assume non-empty lists, malformed or edge-case assembly syntax may pass this stage.
- Attribute parsers consume directive brackets and an identifier but do not validate the directive name in this chunk. Semantic meaning must be enforced elsewhere if specific directives such as no-return or unused are required.
- `ConstantDeclaration` creates a `decl_node n` but does not use it visibly after `decl_makeConst(curident)`. If this is generated to trigger a side effect, it is harmless but can look like dead code to manual maintainers.
- The generated code is marked "do not edit"; direct modifications here are likely overwritten by regenerating from `mc-1.bnf`.

## Unresolved Cross-Chunk References

- The start of `LoopStatement` is outside this chunk; only its final `StatementSequence` and `END` consumption are visible at lines 5919-5921.
- Callers of `WithStatement`, `AsmStatement`, `Declaration`, `DefinitionModule`, and the block parsers are outside this chunk. In particular, the top-level dispatch that decides between program, implementation, and definition modules is in an earlier chunk.
- Definitions of `Expect`, `Ident`, `string`, `ErrorArray`, `FileUnit`, `StatementSequence`, `Expression`, `ConstExpression`, `Type`, `Alignment`, `VariableDeclaration`, `TypeDeclaration`, `FormalReturn`, `IdentList`, `Qualident`, `Designator`, `checkEndName`, and `registerImport` are outside this line range.
- The exact behavior of `decl_*` APIs, including null-return policy, duplicate declaration handling, current-module tracking, and scope-stack invariants, is outside this chunk.
- The generated grammar source `mc-1.bnf` is not visible here, so the report infers production meaning from generated comments and code only.
- Error recovery semantics depend on earlier implementations of `SyntaxError`, `SyntaxCheck`, `PeepToken`, and stop-set membership helpers.
- The module initialization/finalization hooks are empty here, but any runtime that calls them is outside this chunk.

