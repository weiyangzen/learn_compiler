# Chunk Research: chunk_714f7147744b_0001

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp3.cc`
Line range: 1-6333

## Scope

This chunk is the first 6,333 lines of the generated GNU Modula-2 pass-3 parser implementation for `mcp3`. It contains file prologue, C/C++ compatibility typedefs/macros, the `Gmcp3.h` interface include, imported boot-module headers, parser globals, all grammar-rule forward declarations, and implementations from stack/error helpers through procedure heading parsing. The range ends inside the comment for `DefProcedureHeading`, immediately after the complete `Builtin` function; definition-module headings, block/declaration parsing, import/export parsing, asm parsing, the public `mcp3_CompilationUnit` entry point, and module init/fini are outside this chunk.

## APIs And Entry Points

- Public API visible here is `extern "C" bool mcp3_CompilationUnit(void)`, declared near the top but implemented after this chunk.
- Internal parser helpers implemented in this chunk include `push`, `pop`, `replace`, `peep`, `depth`, duplicate/attribute checks, unbounded and indexed array constructors, import/end-name validation, stop-set description, syntax recovery, token expectation, and token readers for identifiers, strings, integers, and reals.
- Grammar implementations in range cover file-unit dispatch, program and implementation modules, constant expressions, constructor syntax, alignment/directive attributes, identifier lists, subrange/array/record/set/pointer/procedure types, variable declarations, designators, expressions, statements, case/loop/with forms, procedure declarations, procedure identifiers, builtin/inline attributes, and procedure headings.
- Many grammar functions are forward-declared in this chunk but implemented later, notably block/declaration/module/import/export/type-definition follow-ons and asm operand parsing.

## Parser State

- File-local state is global and mutable: `WasNoError`, `curisused`, `curstring`, `curident`, `curproc`, `frommodule`, `typeDes`, `typeExp`, `curmodule`, and `stk`.
- `curident` and `curstring` are set by `Ident` and `string` from `mcLexBuf_currentstring` via `nameKey_makekey`; later semantic actions consume those globals.
- `curmodule` is established by `ProgramModule` with `decl_lookupModule` and by `ImplementationModule` with `decl_lookupImp`; scopes are entered/leaved around module bodies.
- `curproc` is set by procedure type, procedure heading, and definition-heading paths; parameter and return-type actions mutate that node.
- `stk` is an `mcStack_stack` used as a semantic-value stack for `decl_node` objects. Type construction, constant expressions, records, variants, ident lists, and parameters rely on strict push/pop depth invariants checked with `mcDebug_assert`.

## Control Flow

- The parser is recursive descent over `mcLexBuf_currenttoken`. Each grammar function accepts three stop-set bitmasks because tokens are partitioned into three 32-token ranges: below `arraytok`, `arraytok` through before `recordtok`, and `recordtok` upward.
- `Expect` consumes the exact token with `mcLexBuf_getToken`, optionally calls `PeepToken` when `Pass1` is enabled, and then calls `SyntaxCheck`. If the token is missing, `MissingToken` reports it and may insert a synthetic token.
- `SyntaxError` reports the unexpected token with `DescribeError` and skips tokens until one matches the supplied stop sets. `PeepToken` attempts recovery by inserting common missing delimiters or separators such as `;`, `]`, `)`, `}`, `.`, `OF`, `END`, and `,`, unless the stop set contains `identtok`.
- Top-level dispatch in this chunk is `FileUnit`: `DEFINITION` goes to `DefinitionModule` (later implementation), while `IMPLEMENTATION MODULE` and `MODULE` go to the implementations present here.
- `ProgramModule` and `ImplementationModule` parse module headers, optional priority, import lists, a `Block` body, ending identifier validation, const-expression completion, scope exit, and final period. `ImplementationModule` enters both the matching definition scope and implementation scope.
- Constant-expression parsing mirrors Modula-2 expression precedence: relation over simple expression, add operators over terms, multiply operators over factors. `ConstExpression` pushes a `decl_makeConstExp()` node; `ConstExpressionNop` parses the same syntax but only creates a local unused const-expression node.
- Type parsing in this range builds declaration nodes: subranges from low/high constant expressions, arrays from index types and element type, records and variants with record-field lists, sets, pointers, procedure types, formal type lists, parameters, return types, and variable declarations.
- Record and variant parsing is stack-sensitive. `RecordType` pushes a record and a `NULL` variant sentinel. `FieldList`, `CaseTag`, and `Varient` repeatedly pop/restore record or variant context, build variant selector/field records, and assert depth preservation.
- Statement parsing dispatches identifiers to assignment/procedure-call syntax, then supports `IF`, `CASE`, `WHILE`, `REPEAT`, `LOOP`, `FOR`, `WITH`, `ASM`, `EXIT`, `RETURN`, and `RETRY`. Nested statement lists are semicolon-separated and many statements are syntactically parsed without semantic AST construction in this pass.
- Procedure declaration parsing in range handles implementation procedures: parse heading, consume semicolon, parse procedure block via a later function, parse trailing identifier, and leave the procedure scope. `ProcedureHeading` supports `__ATTRIBUTE__ __BUILTIN__((Ident))` and `__INLINE__`, enters the procedure scope, optional formal parameters, and `noreturn` attribute syntax.

## Dependencies

- Lexer/token dependencies come from `GmcLexBuf.h` and `GmcReserved.h`: `mcLexBuf_currenttoken`, `mcLexBuf_currentstring`, `mcLexBuf_getToken`, `mcLexBuf_insertToken`, `mcLexBuf_insertTokenAndRewind`, `mcLexBuf_getTokenNo`, and many `mcReserved_*tok` enum values.
- Semantic node construction and symbol-table work is delegated to `Gdecl.h`: module/procedure lookup, scope management, const/type/var declaration mutation, array/subrange/record/set/pointer/procedure/parameter node construction, variant record operations, imported-symbol lookup/importing, enum-position reset, and const-expression completion.
- Diagnostics depend on `GmcError.h`, `GmcMetaError.h`, `GmcPrintf.h`, `GmcDebug.h`, and `GDynamicStrings.h` for source-positioned strings, formatted meta-errors, debug prints, and assertions.
- Name interning uses `GnameKey.h`; string and identifier tokens become `nameKey_Name` values that drive later lookups and attribute validation.
- Semantic value stack operations depend on `GmcStack.h`, with raw pointer casts between `decl_node` and `void *`.
- The file is generated from `mcp3`/`mc-3.bnf`; comments include the grammar productions and embedded semantic actions that produced the C++ code.

## Risks And Invariants

- The code is generated and should not be manually refactored without changing the generator or grammar source. Local edits are likely to be overwritten.
- Stop-set bit arithmetic assumes token ordinal ranges match the generated partitioning. The comments explicitly avoid direct ordering comparisons in some places, but many generated conditions still depend on `arraytok` and `recordtok` boundaries.
- Parser state is entirely file-global and not reentrant. Concurrent parses or nested parse attempts would share `curident`, `curproc`, `curmodule`, and `stk`.
- Stack balance is a central invariant. Many semantic actions rely on exact push/pop depth; a missed `pop()` after a syntax-recovered path can corrupt later type, record, variant, or parameter construction.
- `checkDuplicate` is empty in this generated output, so duplicate identifier insertion results from `decl_putIdent` are ignored in this chunk unless enforced elsewhere.
- `ConstExpressionNop` creates a local `decl_makeConstExp()` but does not push it; this appears intentional for syntax-only constant expressions, but any downstream assumption that it leaves a value on `stk` would be wrong.
- `importInto` reports missing exports and import name clashes but does not set `WasNoError` directly; error severity and parse result behavior depend on `mcMetaError`/later entry-point handling.
- `MissingToken` inserts most missing tokens, but intentionally does not insert identifiers, integers, reals, or strings. Recovery paths after missing lexical values can therefore continue with stale `curident`/`curstring` from previous tokens.
- `Pass1` is defined as `false`, so the `PeepToken` insertion path inside `Expect` is compiled but normally inactive. Any change to `Pass1` materially changes recovery behavior.
- This chunk ends at line 6333 before `DefProcedureHeading` implementation. The visible comment and prototype cannot be treated as complete behavior for definition-module procedure declarations.

## Unresolved Cross-Chunk References

- `DefinitionModule`, `Definition`, `TypeDeclaration`, `PushQualident`, `SimpleType`, `Type`, and import/export/module declaration functions are declared or called here but implemented after this range.
- `DefProcedureHeading` starts just beyond the chunk boundary; this chunk only includes its grammar comment through line 6333.
- `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, declaration parsing, formal-parameter sections, and module/import/export bodies are called by implemented functions but their implementations are outside the range.
- `AsmStatement`, `AsmOperands`, operand lists, named operands, asm elements, and trash lists are called from statement parsing or forward-declared here but implemented later.
- The final public parse entry `mcp3_CompilationUnit`, including initialization of `WasNoError`, stack setup, initial token acquisition, EOF expectations, and return value, is outside this chunk.
- `_M2_mcp3_init` and `_M2_mcp3_fini` are outside this range, so module lifecycle initialization/finalization behavior is not visible here.
