# Chunk Research: chunk_279c73d7201b_0002

Source path: `sources/gcc/gcc/m2/mc-boot/Gmcp2.cc`
Line range: 6065-7638

## Scope

This chunk covers the tail of `Gmcp2.cc`, a generated recursive-descent parser for GNU Modula-2 bootstrap parsing. The visible code parses structured statements, procedure headings and blocks, module declarations, definition-module syntax, definition-side type declarations, inline assembly operands, and the exported compilation-unit entry point.

All parser routines in this range share the same signature pattern:

```c++
static void RuleName (mcp2_SetOfStop0 stopset0,
                      mcp2_SetOfStop1 stopset1,
                      mcp2_SetOfStop2 stopset2)
```

The three stop-set bitmask parameters are threaded through all grammar calls to support syntax recovery. Dispatch is driven almost entirely by the global `mcLexBuf_currenttoken`, token constants from `mcReserved_*`, `Expect(...)`, and subordinate grammar routines.

## APIs and Grammar Routines

### Statement Forms

- `WhileStatement` at lines 6067-6074 parses `WHILE Expression DO StatementSequence END`.
- `RepeatStatement` at lines 6086-6092 parses `REPEAT StatementSequence UNTIL Expression`.
- `ForStatement` at lines 6105-6121 parses `FOR Ident := Expression TO Expression [BY ConstExpression] DO StatementSequence END`.
- `LoopStatement` at lines 6132-6137 parses `LOOP StatementSequence END`.
- `WithStatement` at lines 6149-6156 parses `WITH Designator DO StatementSequence END`.

These functions are leaf-level statement parsers called from the broader `Statement` dispatcher defined before this chunk. They do not build statement AST nodes in this visible code; their visible behavior is syntax recognition and stop-set propagation.

### Procedure Declarations and Headings

- `ProcedureDeclaration` at lines 6168-6174 parses a full implementation procedure as `ProcedureHeading ; ProcedureBlock Ident`.
- `ProcedureIdent` at lines 6187-6191 consumes an identifier and resolves it with `decl_lookupSym(curident)`, storing the result in global `curproc`.
- `DefineBuiltinProcedure` at lines 6204-6232 parses optional implementation-side markers: either `__ATTRIBUTE__ __BUILTIN__ (( Ident ))` or `__INLINE__`.
- `ProcedureHeading` at lines 6246-6257 parses `PROCEDURE`, optional builtin metadata, the procedure name, enters the procedure scope with `decl_enterScope(curproc)`, then optionally parses `FormalParameters` and a directive-style no-return attribute.
- `Builtin` at lines 6268-6290 parses optional definition-side `__BUILTIN__` or `__INLINE__`.
- `DefProcedureHeading` at lines 6303-6313 parses procedure headings in definition modules. It resolves the procedure with `ProcedureIdent`, optionally parses `DefFormalParameters`, and accepts `AttributeNoReturn`, but unlike `ProcedureHeading` does not visibly call `decl_enterScope`.

### Blocks, Exceptions, and Declarations

- `ProcedureBlock` at lines 6327-6341 parses zero or more nested declarations, an optional `BEGIN ProcedureBlockBody`, required `END`, then calls `decl_leaveScope()`. This balances the `decl_enterScope(curproc)` call in `ProcedureHeading`.
- `Block` at lines 6353-6363 parses module/local block declarations, `InitialBlock`, `FinalBlock`, and final `END`.
- `InitialBlock` at lines 6374-6381 optionally parses `BEGIN InitialBlockBody`.
- `FinalBlock` at lines 6392-6399 optionally parses `FINALLY FinalBlockBody`.
- `InitialBlockBody`, `FinalBlockBody`, and `ProcedureBlockBody` at lines 6410-6456 all parse a `NormalPart` and optional `EXCEPT ExceptionalPart`.
- `NormalPart` and `ExceptionalPart` at lines 6467-6484 are thin wrappers over `StatementSequence`.
- `Declaration` at lines 6499-6550 dispatches implementation declarations: `CONST`, `TYPE`, `VAR`, `ProcedureDeclaration`, or `ModuleDeclaration`, each with semicolon handling.

### Formal Parameters

- `DefFormalParameters` at lines 6562-6571 and `FormalParameters` at lines 6616-6625 parse parenthesized formal parameter lists followed by `FormalReturn`.
- `DefMultiFPSection` at lines 6583-6604 and `MultiFPSection` at lines 6675-6696 dispatch between extended formal parameters and normal `FPSection`, with recursive semicolon-separated continuation.
- `AttributeNoReturn` and `AttributeUnused` at lines 6636-6663 parse a directive bracket token pair containing one identifier. The grammar comments render the directive contents as empty quotes because token names encode the directive delimiters.
- `FPSection` at lines 6708-6724 dispatches to `NonVarFPSection` or `VarFPSection`.
- `DefExtendedFP` and `ExtendedFP` at lines 6735-6778 parse either an optional argument syntax or variadic `...`.
- `VarFPSection` at lines 6790-6800 parses `VAR IdentList : FormalType [AttributeUnused]`.
- `NonVarFPSection` at lines 6811-6820 parses `IdentList : FormalType [AttributeUnused]`.
- `OptArg` at lines 6832-6844 parses implementation-side optional arguments where the default expression is optional.
- `DefOptArg` at lines 6856-6865 parses definition-side optional arguments where `= ConstExpression` is required.
- `FormalType` at lines 6876-6885 parses zero or more `ARRAY OF` prefixes followed by `Qualident`.

### Module, Import, and Export Syntax

- `ModuleDeclaration` at lines 6898-6918 parses nested `MODULE Ident [Priority] ;`, repeated imports, optional export, body `Block`, and trailing identifier.
- `Priority` at lines 6929-6934 parses a bracketed constant expression.
- `Export` at lines 6947-6972 parses `EXPORT`, optional `QUALIFIED` or `UNQUALIFIED`, an `IdentList`, and a semicolon.
- `FromImport` at lines 6983-6990 parses `FROM Ident IMPORT IdentList ;`.
- `ImportModuleList` at lines 7001-7010 parses comma-separated identifiers.
- `WithoutFromImport` at lines 7021-7026 parses `IMPORT ImportModuleList ;`.
- `Import` at lines 7037-7053 dispatches between `FromImport` and `WithoutFromImport`.

### Definition Modules and Definition-Side Types

- `DefinitionModule` at lines 7077-7110 parses `DEFINITION MODULE [FOR string] Ident ;`, sets `curmodule = decl_lookupDef(curident)`, enters the module scope, parses imports, optional export, repeated `Definition` declarations, checks the closing name, leaves scope, and marks enums complete with `decl_setEnumsComplete(curmodule)`.
- `DefQualident` at lines 7134-7152 resolves an identifier with `decl_lookupSym(curident)`, optionally parses `. Ident`, verifies the first component is a definition module with `decl_isDef(typeExp)`, then resolves the second component with `decl_lookupInScope(typeExp, curident)`.
- `DefOptSubrange` at lines 7166-7182 optionally parses a `SubrangeType`. The visible generated code contains an unreachable `else` inside an `if (currenttoken == lsbratok)` block that would otherwise call `decl_putType(typeDes, typeExp)`.
- `DefTypeEquiv` at lines 7193-7197 parses a definition-module type equivalence as `DefQualident DefOptSubrange`.
- `DefEnumIdentList` at lines 7218-7237 creates an enum node with `decl_makeEnum()`, creates fields with `decl_makeEnumField(n, curident)`, and assigns the enum to `typeDes` with `decl_putType(typeDes, n)` when `typeDes` is non-null.
- `DefEnumeration` at lines 7248-7253 wraps the definition enum list in parentheses.
- `DefSimpleType` at lines 7265-7286 dispatches among type equivalence, enumeration, and subrange.
- `DefType` at lines 7299-7335 dispatches among definition simple types, arrays, records, sets, pointers, and procedure types.
- `DefTypeDeclaration` at lines 7349-7374 parses repeated definition type declarations. Each identifier is resolved into global `typeDes`; a bare semicolon is accepted for opaque/incomplete type declarations, while `= DefType Alignment ;` parses a full type definition.
- `DefConstantDeclaration` at lines 7385-7390 parses `Ident = ConstExpression`.
- `Definition` at lines 7404-7448 dispatches definition-module declarations: `CONST`, `TYPE`, `VAR`, and procedure heading declarations.

### Inline Assembly Grammar

- `AsmStatement` at lines 7460-7470 parses `ASM [VOLATILE] ( AsmOperands )`.
- `AsmOperands` at lines 7481-7488 parses the template string and optional operand spec.
- `AsmOperandSpec` at lines 7500-7517 parses up to three colon-separated sections: output operands, input operands, and clobber/trash list.
- `AsmList` at lines 7528-7540 parses an optional first `AsmElement` followed by comma-separated elements. Empty sections are allowed because the first element is optional.
- `NamedOperand` at lines 7551-7556 parses `[ Ident ]`.
- `AsmOperandName` at lines 7567-7573 optionally parses `NamedOperand`.
- `AsmElement` at lines 7585-7592 parses optional operand name, constraint string, parenthesized expression.
- `TrashList` at lines 7603-7615 parses optional string then comma-separated strings.

### Exported Entry Points

- `extern "C" bool mcp2_CompilationUnit(void)` at lines 7623-7630 resets global `WasNoError` to `true`, parses a `FileUnit` with EOF as the top-level stop token, and returns `WasNoError`.
- `extern "C" void _M2_mcp2_init(...)` and `_M2_mcp2_fini(...)` at lines 7632-7638 are empty module lifecycle hooks with unused Modula-2 runtime arguments.

## Control Flow

The parser is a direct recursive-descent implementation of the grammar comments above each function. Most routines:

1. Check or consume the leading token with `Expect(...)`.
2. Parse subordinate grammar rules, extending stop sets with bitwise OR to improve recovery at natural following tokens.
3. Use `if`/`else if` token dispatch for alternatives.
4. Use `while (mcLexBuf_currenttoken == ...)` or bitmask membership checks for repetitions.
5. Report invalid alternatives with `ErrorArray(...)`.

The major visible flow from this chunk is:

- Top-level parser entry `mcp2_CompilationUnit` -> `FileUnit` outside this chunk.
- `FileUnit` may route to definition-module parsing, implementation/program module parsing, or other file unit forms outside this chunk.
- Definition-module parsing in this chunk flows through `DefinitionModule` -> imports/exports -> repeated `Definition` -> `DefConstantDeclaration`, `DefTypeDeclaration`, `DefVariableDeclaration`, or `DefProcedureHeading`.
- Implementation module and nested module parsing flow through `ModuleDeclaration` -> imports/exports -> `Block` -> declarations -> procedure/module/type/var/const parsing.
- Procedure parsing flows through `ProcedureDeclaration` -> `ProcedureHeading` -> scope entry -> optional parameters -> `ProcedureBlock` -> declarations/body -> scope leave.
- Statement parsing from earlier dispatchers can enter the statement routines in this chunk, and inline ASM parsing can re-enter the expression parser via `AsmElement`.

Error recovery is decentralized through each `Expect` call's stop-set arguments. The token bitmask expressions are generated and verbose, but semantically encode FIRST/FOLLOW sets for the next grammar position.

## State and Side Effects

Visible global state touched in this chunk:

- `mcLexBuf_currenttoken`: the current lookahead token, read by every grammar decision.
- `WasNoError`: reset by `mcp2_CompilationUnit`; presumably cleared by error handling routines outside this chunk.
- `curident`: populated by `Ident(...)` outside this chunk and consumed by semantic actions.
- `curproc`: assigned by `ProcedureIdent` from `decl_lookupSym(curident)`.
- `curmodule`: assigned in `DefinitionModule` from `decl_lookupDef(curident)`.
- `typeDes`: assigned in `DefTypeDeclaration` from `decl_lookupSym(curident)` and used by definition type builders.
- `typeExp`: assigned in `DefQualident` and used by `DefOptSubrange`/`DefTypeEquiv`.

Visible semantic side effects:

- Scope entry/exit: `decl_enterScope(curproc)` in `ProcedureHeading`, `decl_leaveScope()` in `ProcedureBlock`, `decl_enterScope(curmodule)` and `decl_leaveScope()` in `DefinitionModule`.
- Definition-module finalization: `checkEndName(curmodule, curident, "definition module", 17)` and `decl_setEnumsComplete(curmodule)`.
- Type construction: `decl_makeEnum`, `decl_makeEnumField`, and `decl_putType` in definition enumeration handling.
- Symbol resolution and validation: `decl_lookupSym`, `decl_lookupDef`, `decl_isDef`, and `decl_lookupInScope`.

Most other routines in this range are syntax-only wrappers and do not visibly build AST nodes or emit code.

## Dependencies

Internal parser dependencies visible or referenced:

- Token/error machinery: `Expect`, `ErrorArray`, token constants under `mcReserved_*`, and `mcLexBuf_currenttoken`.
- Lexeme helpers: `Ident`, `string`, `Integer`, `Real` from earlier declarations/definitions.
- Expression/type helpers from earlier chunks: `Expression`, `ConstExpression`, `SubrangeType`, `TypeDeclaration`, `Type`, `ArrayType`, `RecordType`, `SetType`, `PointerType`, `ProcedureType`, `Alignment`, `Qualident`, `IdentList`, `VariableDeclaration`, `DefVariableDeclaration`, `FormalReturn`.
- Statement helpers from surrounding code: `StatementSequence`, `Designator`, `AssignmentOrProcedureCall`, earlier statement dispatchers, and `FileUnit`.
- Semantic declaration module: `decl_lookupSym`, `decl_enterScope`, `decl_leaveScope`, `decl_lookupDef`, `decl_setEnumsComplete`, `decl_isDef`, `decl_lookupInScope`, `decl_makeEnum`, `decl_makeEnumField`, `decl_putType`, and the `decl_node` type.
- Module-name checking helper: `checkEndName`.

External integration visible at the tail:

- `mcp2_CompilationUnit` has C linkage and is the likely public API consumed by later compiler bootstrap phases.
- `_M2_mcp2_init` and `_M2_mcp2_fini` use the Modula-2 generated module lifecycle convention but do no work in this file.

## Risks and Edge Cases

- The generated bitmask checks rely on token enum ordering and valid shift ranges. Any change to `mcReserved_toktype` ordering can silently break FIRST/FOLLOW dispatch.
- The parser is heavily global-state-based. Reentrancy and parallel parsing would be unsafe unless the lexer buffer, semantic globals, and error state are made instance-local elsewhere.
- `ProcedureHeading` enters a procedure scope before parsing formal parameters and the body, while `ProcedureBlock` always leaves the scope after consuming `END`. If syntax recovery skips or misorders procedure-block parsing, scope balance depends on the surrounding generated recovery logic.
- `DefProcedureHeading` resolves a procedure symbol but does not visibly enter a scope. This may be intentional for definition-module declarations, but full semantics depend on declaration-module behavior outside this chunk.
- `DefOptSubrange` appears suspicious: when `currenttoken == '['`, it always calls `SubrangeType`, and the generated `else` branch containing `decl_putType(typeDes, typeExp)` is unreachable inside the outer identical condition. If no subrange is present, the function does nothing, so a plain type equivalence may not call `decl_putType` in this visible code. This may be a generator artifact or may be compensated elsewhere, but it is a chunk-local semantic risk.
- `DefQualident` calls `decl_isDef(typeExp)` before checking whether `typeExp` is null. If `decl_lookupSym` can return null for the first component, null-safety depends on `decl_isDef`.
- `DefEnumIdentList` assigns `f = decl_makeEnumField(...)` but never uses `f`. This is probably retained for generated-code fidelity or side effects.
- Inline ASM operand grammar permits empty ASM lists in colon sections. This matches GCC-style asm syntax but may accept constructs whose later semantic validation must reject or normalize.
- The top-level `mcp2_CompilationUnit` only returns `WasNoError`; all parse products and diagnostics are communicated through globals and external semantic modules.

## Unresolved Cross-Chunk References

- The implementations of `Expect`, `SyntaxError`, stop-set recovery, and `WasNoError` mutation are outside this chunk. They determine whether these grammar functions can recover safely after invalid input.
- `FileUnit` is outside this chunk and is the direct caller from `mcp2_CompilationUnit`; whole-file entry behavior cannot be fully described from this chunk alone.
- Earlier chunks define expression, type, declaration, statement-dispatch, and lexer terminal routines used here.
- The declaration/semantic module (`decl_*`) is external to this chunk. The exact AST/symbol-table effects of parsing declarations and types are inferred only from function names and visible calls.
- The behavior of module end-name validation (`checkEndName`) and enum-completion semantics (`decl_setEnumsComplete`) is external.
- How inline ASM parse results are represented is unresolved here; this chunk only validates syntax and calls expression/string parsers.
