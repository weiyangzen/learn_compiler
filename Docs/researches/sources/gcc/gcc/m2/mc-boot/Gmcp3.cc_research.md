# Research: sources/gcc/gcc/m2/mc-boot/Gmcp3.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_714f7147744b_0001: lines 1-6333
- chunk_110ba6f22f06_0002: lines 6334-7855

## Synthesized Findings

### chunk_714f7147744b_0001 lines 1-6333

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


### chunk_110ba6f22f06_0002 lines 6334-7855

# Chunk Research: chunk_110ba6f22f06_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp3.cc`
Line range: 6334-7855

## Scope

This chunk covers the late grammar productions in the generated `mcp3` recursive-descent parser: definition procedure headings, procedure/program/module blocks, declaration dispatch, formal-parameter parsing, attributes on procedures and parameters, local module/import/export handling, definition modules, type-name and type-declaration handling, inline `ASM` operands, and the exported parser entry/fini hooks.

The code is generated from grammar comments embedded immediately before each function. Almost every parser function has the same API shape: `static void Name(mcp3_SetOfStop0 stopset0, mcp3_SetOfStop1 stopset1, mcp3_SetOfStop2 stopset2)`, reads `mcLexBuf_currenttoken`, consumes tokens through `Expect`, delegates to subproductions, and extends stopsets for syntax recovery.

## APIs

- `DefProcedureHeading` parses definition-module procedure headings: `PROCEDURE`, optional `Builtin`, a definition procedure identifier, optional definition formal parameters, and optional no-return attribute. It updates the current procedure through `DefProcedureIdent`, `DefFormalParameters`, and `AttributeNoReturn`.
- `ProcedureBlock`, `Block`, `InitialBlock`, `FinalBlock`, `InitialBlockBody`, `FinalBlockBody`, and `ProcedureBlockBody` parse declaration sections and executable statement bodies. They delegate declarations to `Declaration`, body statements to `StatementSequence` via `NormalPart`/`ExceptionalPart`, and optional exception handlers to `ExceptionalPart`.
- `Declaration` dispatches implementation/local declarations for `CONST`, `TYPE`, `VAR`, `PROCEDURE`, and nested `MODULE`. It calls `ConstantDeclaration`, `TypeDeclaration`, `VariableDeclaration`, `ProcedureDeclaration`, or `ModuleDeclaration`, enforcing semicolons where needed.
- `DefFormalParameters` and `FormalParameters` wrap formal parameter lists in `decl_paramEnter(curproc)` / `decl_paramLeave(curproc)`, parse either definition or implementation parameter sections, then parse `FormalReturn`.
- `DefMultiFPSection`, `MultiFPSection`, `FPSection`, `DefExtendedFP`, and `ExtendedFP` parse semicolon-separated formal sections, optional-argument syntax in square brackets, and `...` varargs.
- `AttributeNoReturn`/`NoReturn` parse procedure directive brackets and set `decl_setNoReturn(curproc, true)` plus `checkReturnAttribute()`. The generated unreachable alternative inside `AttributeNoReturn` would set no-return false, but the outer `if` only enters on `ldirectivetok`, so the false branch is dead as emitted.
- `AttributeUnused`/`Unused` parse parameter directive brackets, set global `curisused = false`, and call `checkParameterAttribute()`.
- `VarFPSection` and `NonVarFPSection` parse `VAR` and value parameter sections respectively. Both gather an identifier list and formal type from the parser stack, default `curisused` to true, allow an optional unused attribute, then call `decl_addVarParameters` or `decl_addNonVarParameters`.
- `OptArg` parses implementation optional parameters `[id: type [= const]]`; `DefOptArg` parses definition optional parameters `[id: type = const]`. Both call `decl_addOptParameter(curproc, id, type, init)`.
- `FormalType` parses zero or more `ARRAY OF` prefixes followed by `PushQualident`, then calls `pushNunbounded(c)` to turn the named type into an unbounded-array formal type with `c` dimensions.
- `ModuleDeclaration`, `Priority`, `Export`, `FromIdentList`, `FromImport`, `ImportModuleList`, `WithoutFromImport`, and `Import` parse local modules, priority expressions, export clauses, and both `FROM M IMPORT x` and plain `IMPORT M` forms. `FromImport` uses `decl_lookupDef`; `FromIdentList` imports each identifier with `importInto(frommodule, curident, curmodule)`.
- `DefinitionModule` parses a full definition module, including optional `FOR` string, imports, export clause, definitions, closing identifier, final period, end-name checking, const-expression completion, and scope leave.
- `PushQualident`, `OptSubrange`, `TypeEquiv`, `EnumIdentList`, `Enumeration`, `SimpleType`, `Type`, `TypeDeclaration`, and `Definition` implement definition/type grammar. These functions are stack-oriented and use `typeExp`, `typeDes`, `push`, `replace`, `pop`, and `depth` to construct declaration/type nodes.
- `AsmStatement`, `AsmOperands`, `AsmOperandSpec`, `AsmList`, `NamedOperand`, `AsmOperandName`, `AsmElement`, and `TrashList` parse Modula-2 inline assembly syntax: optional `VOLATILE`, template string, colon-separated output/input/clobber lists, named operands, constraint strings, and operand expressions.
- `mcp3_CompilationUnit` is the exported C entry point. It initializes `stk`, resets `WasNoError`, parses `FileUnit` with EOF as the required stop token, kills the stack, and returns parse viability. `_M2_mcp3_init` and `_M2_mcp3_fini` are empty module lifecycle hooks.

## Control Flow

- Block parsing is declaration-first. `ProcedureBlock` and `Block` consume as many declarations as the current token permits, then parse optional `BEGIN` and/or `FINALLY` sections, and finally require `END`.
- Body parsing is normalized through `NormalPart` and `ExceptionalPart`; both simply call `StatementSequence`. The three body wrappers differ mostly by their enclosing context and stopsets, not by statement semantics.
- Declaration parsing is token-dispatch based. For `CONST` and `VAR`, the parser consumes a keyword, loops over identifiers, parses individual declarations, and requires semicolons after each item. For `TYPE`, `TypeDeclaration` owns the internal loop and semicolon handling. For procedure and module declarations, one declaration is parsed and followed by a required semicolon.
- Formal parameter parsing enters parameter scope/state before inspecting section content and always leaves after the closing parenthesis before parsing a return type. This makes return type parsing logically outside the parameter-list scope while still associated with `curproc`.
- Parameter sections are recursive rather than iterative after semicolons: after parsing one `FPSection`, a semicolon triggers a recursive call to `DefMultiFPSection` or `MultiFPSection`. Extended parameters (`[...]` or `...`) are terminal alternatives and do not parse trailing semicolon-separated sections inside these functions.
- `DefExtendedFP` adds a varargs parameter node on `...` through `decl_addParameter(curproc, decl_makeVarargs())`; `ExtendedFP` consumes `...` without that side effect. The difference reflects definition versus implementation parameter treatment and needs surrounding chunks for full semantic intent.
- Optional parameter parsing differs between definitions and implementations. `DefOptArg` requires `=` and a constant expression, while `OptArg` permits the initializer to be absent and passes `NULL` as `init`.
- `DefinitionModule` is the strongest stateful parser in this span: after reading the module name and semicolon, it resolves `curmodule`, enters its scope, resets enum positions, processes imports/exports/definitions, checks the closing name, marks const expressions complete, and leaves scope.
- `PushQualident` first pushes `decl_lookupSym(curident)` and reports a meta error if it is `NULL`. If a dot follows, it verifies the first component is a definition module, resolves the second component with `decl_lookupInScope`, replaces the top stack node, and reports an error on failure.
- `SimpleType` records stack depth before dispatching to `TypeEquiv`, `Enumeration`, or `SubrangeType`, then asserts exactly one node was pushed. `TypeDeclaration` later pops the constructed type and installs it into `typeDes`.
- Inline assembly parsing is syntactic only in this chunk. The string tokens, named operand identifiers, constraint strings, expressions, and clobber strings are consumed, but this chunk does not construct an assembly AST node or attach operands to parser state.
- `mcp3_CompilationUnit` relies on `FileUnit` to drive the whole-file grammar and on `WasNoError` being cleared by earlier error helpers. It always destroys the parser stack before returning.

## State

- Global parser state used here includes `mcLexBuf_currenttoken`, `curproc`, `curmodule`, `frommodule`, `typeDes`, `typeExp`, `curisused`, `stk`, and `WasNoError`.
- `curproc` is read by formal-parameter, return-attribute, and parameter-addition functions. It is set in earlier procedure-heading/type productions outside this chunk and must be valid before these routines run.
- `curmodule` is assigned in `DefinitionModule` from `decl_lookupDef(curident)` and is used as the target for imports and scope management. `ModuleDeclaration` in this chunk parses a nested module name and body but, in this emitted code, does not itself update `curmodule`.
- `frommodule` is set by `FromImport` and consumed immediately by `FromIdentList` to import selected names into `curmodule`.
- `curisused` is a per-parameter flag reset to true by `VarFPSection` and `NonVarFPSection`; `Unused` can set it false before the section is committed to the declaration layer.
- The stack `stk` carries semantic nodes. This span pushes looked-up symbols and type nodes, replaces qualified identifiers, pops formal type/name-list/default expression nodes, and asserts depth for `SimpleType`. Stack initialization and teardown occur in `mcp3_CompilationUnit`.
- `typeExp` mirrors the current type expression node pushed or replaced on `stk`; `typeDes` holds the descriptor being completed by `TypeDeclaration`.
- `WasNoError` is reset to true at compilation-unit entry and returned to callers; syntax and semantic error helpers outside this chunk are responsible for clearing it.

## Dependencies

- Parser mechanics come from earlier helpers: `Expect`, `Ident`, `string`, `ErrorArray`, `SyntaxCheck`, `PeepToken`, stopset bit masks, and `mcLexBuf_currenttoken`.
- Statement and expression parsing is delegated out of this chunk to `StatementSequence`, `Expression`, `ConstExpression`, and `ConstExpressionNop`.
- Declaration parsing depends on earlier or cross-chunk productions: `ConstantDeclaration`, `VariableDeclaration`, `ProcedureDeclaration`, `ProcedureIdent`/`DefProcedureIdent`, `Builtin`, `FormalReturn`, `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `SubrangeType`, and `Alignment`.
- Semantic construction and symbol-table operations come from `decl_*` APIs: `decl_paramEnter`, `decl_paramLeave`, `decl_setNoReturn`, `decl_addParameter`, `decl_makeVarargs`, `decl_addVarParameters`, `decl_addNonVarParameters`, `decl_addOptParameter`, `decl_lookupDef`, `decl_enterScope`, `decl_resetEnumPos`, `decl_setConstExpComplete`, `decl_leaveScope`, `decl_lookupSym`, `decl_isDef`, `decl_lookupInScope`, `decl_putSubrangeType`, `decl_makeEnum`, `decl_makeEnumField`, and `decl_putType`.
- Stack utilities are local helpers defined earlier in the file: `push`, `pop`, `replace`, `depth`, and `pushNunbounded`.
- Error and validation helpers used here but defined earlier include `checkReturnAttribute`, `checkParameterAttribute`, `importInto`, `checkEndName`, `mcMetaError_metaError1`, and `mcDebug_assert`.
- Token names and values come from `mcReserved_*` definitions. The code relies on token ranges split across three stopset integer types (`eof..array`, `array..record`, and `record..`).

## Risks

- The generated `AttributeNoReturn` optional-alternative structure contains a dead `decl_setNoReturn(curproc, false)` branch because the outer condition and inner condition both test `ldirectivetok`. If the intended default was to explicitly clear no-return when no directive appears, this emitted code does not do it.
- `NoReturn` and `Unused` parse any identifier inside directive brackets and rely on `checkReturnAttribute` / `checkParameterAttribute` to validate the directive name. Until those helpers run, the grammar alone accepts arbitrary directive identifiers.
- Recursive parsing of semicolon-separated formal sections can grow call depth with very long parameter lists. This is normal for generated recursive descent but could matter for machine-generated source with unusually large signatures.
- `FormalParameters` calls `decl_paramLeave(curproc)` only after successfully reaching the closing parenthesis in normal control flow. If `Expect` performs non-local recovery or errors without returning, the declaration layer must tolerate an unbalanced parameter-enter state.
- `PushQualident` calls `decl_isDef(typeExp)` even after reporting that `typeExp == NULL` if a period follows. Safety depends on `decl_isDef(NULL)` being valid or the earlier meta error changing control flow.
- `OptSubrange` assumes `SubrangeType` leaves exactly two nodes on the stack in the expected order. It pops `s` then `q`, calls `decl_putSubrangeType(s, q)`, and pushes `s`; incorrect stack discipline in `SubrangeType` would silently corrupt type construction except for assertions elsewhere.
- `EnumIdentList` stores the result of `decl_makeEnumField` in a local `f` that is not read. This is probably generated to preserve semantic action shape, but errors from field construction can only surface through side effects inside `decl_makeEnumField`.
- `TypeDeclaration` allows a bare `Ident ';'` after setting `typeDes = decl_lookupSym(curident)` but without assigning a type in this chunk. That likely represents forward/incomplete type declarations, but completion requirements are enforced elsewhere.
- `ModuleDeclaration` parses the trailing identifier after `Block` but does not call `checkEndName` in this emitted chunk. Program, implementation, and definition modules do check closing names elsewhere, so nested/local module name validation may rely on another semantic layer or may be missing.
- Plain `IMPORT module` only parses module names via `ImportModuleList`; this chunk shows no semantic import call for that form, unlike `FROM ... IMPORT ...`. The side effect may occur in `Ident`, earlier symbol setup, or another pass, but it is not visible here.
- Inline assembly syntax accepts empty operand lists after colons (`AsmList` is optional at its start) and comma-led lists because `AsmList` first optionally parses an element, then loops on commas. That may intentionally model GCC asm syntax, but it gives permissive parse shapes that semantic validation must later reject or interpret.
- `mcp3_CompilationUnit` has no cleanup guard around `FileUnit`; if parser helpers can longjmp/throw, `mcStack_kill(&stk)` would be skipped. Generated Modula-2 C++ likely assumes error recovery returns normally.

## Unresolved Cross-Chunk References

- The exact semantics of `Expect`, token peeking, syntax recovery, and `WasNoError` mutation are defined earlier and are required to know whether parser functions continue after hard syntax errors.
- Procedure-heading setup before this chunk sets `curproc`, enters/leaves procedure scopes, and defines `ProcedureDeclaration`; those details determine whether parameter parsing and no-return attributes attach to the correct declaration node.
- Statement and expression productions outside this span determine the actual AST/semantic side effects of `BEGIN`, `FINALLY`, `EXCEPT`, optional default expressions, priority expressions, and inline asm operand expressions.
- Type constructors outside this chunk (`ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `SubrangeType`, `Alignment`, and `pushNunbounded`) define most of the stack contracts assumed by `Type`, `SimpleType`, `OptSubrange`, and `FormalType`.
- The declaration layer APIs are external to this source chunk; their behavior on `NULL` nodes, duplicate identifiers, unresolved definition modules, incomplete type declarations, import conflicts, and attribute-name validation is not visible here.
- Whole-file grammar around `FileUnit` is needed to know when `DefinitionModule` versus implementation/program module parsing is selected and how final EOF is enforced.

