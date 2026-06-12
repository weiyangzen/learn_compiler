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
