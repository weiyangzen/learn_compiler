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
