# Research: sources/gcc/gcc/m2/gm2-compiler/PCSymBuild.def

## Purpose
`PCSymBuild.def` declares the pass-C symbol-building interface for GNU Modula-2. Its comments describe pass C as the phase that maintains scope, resolves import/export state, and assigns types to constructor constants after earlier parsing and symbol creation passes have produced token-stack state.

## Important APIs/Data Structures
- Module and procedure scope builders: `PCStartBuildDefModule`, `PCEndBuildDefModule`, `PCStartBuildImpModule`, `PCEndBuildImpModule`, `PCStartBuildProgModule`, `PCEndBuildProgModule`, `PCStartBuildInnerModule`, `PCEndBuildInnerModule`, `PCStartBuildProcedure`, `PCEndBuildProcedure`, `PCEndBuildForward`.
- Procedure heading support: `PCBuildProcedureHeading`.
- Import resolution hooks: `PCBuildImportOuterModule`, `PCBuildImportInnerModule`.
- Constant construction and typing helpers: `BuildConst`, `BuildRelationConst`, `BuildUnaryConst`, `BuildBinaryConst`, `PushConstFunctionType`, `PushIntegerType`, `PushRType`, `PushStringType`, `PushConstType`, `PushConstAttributeType`, `PushConstAttributePairType`, `PushConstructorCastType`, `ResolveConstTypes`.
- State helpers are implicit rather than explicit data structures; comments repeatedly describe an operand stack contract where names, procedure symbols, import tokens, and counts are pushed by earlier passes and consumed here.

## Control Flow
This file is declarative, so runtime control flow is defined by consumers rather than locally implemented. The exposed API implies a phase pipeline:
1. Earlier parsing passes push symbols and token metadata onto a shared stack.
2. Pass C starts module or procedure scopes with the `PCStart...` routines.
3. Matching `PCEnd...` routines validate closing names and discard stack frames.
4. Import-building routines consume stack-encoded import lists and attach them to outer or inner module scopes.
5. Constant-building routines progressively assemble constructor and expression nodes, then `ResolveConstTypes` performs a late type-fixup sweep.

## Dependencies
The file declares no imports, so it intentionally hides its implementation dependencies. The comments and API names imply coupling to parser stack management, module/procedure symbol records, import/export bookkeeping, and constant/type resolution services, most likely through `SymbolTable` and later pass modules.

## Integration Points
- Upstream integration: parser and earlier semantic passes must obey the documented stack layouts exactly.
- Downstream integration: later code generation and checking phases rely on pass C having resolved constructor types and import/export bindings.
- Cross-module integration is especially strong with module/procedure lifecycle code and constant-expression handling.

## Risks
- The API is stack-protocol heavy. Incorrect push/pop ordering in callers will cause silent semantic corruption or mismatched name checks.
- Several procedures have minimal comments, which raises maintenance risk around constructor attribute typing and designator-constant handling.
- Because this is only a definition module, interface drift against its implementation would be caught late at build time.

## Test/Build Signals
- The file is a Modula-2 definition module and must compile in lockstep with its implementation counterpart.
- The detailed stack-shape comments are the main verification signal; regressions are likely to surface as parser/semantic pass failures rather than localized unit tests.
- No standalone test hooks or build logic are present in the file itself.
