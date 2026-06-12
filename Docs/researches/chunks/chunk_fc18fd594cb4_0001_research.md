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
