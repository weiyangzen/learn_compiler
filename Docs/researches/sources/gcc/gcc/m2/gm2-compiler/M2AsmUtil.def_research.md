# Research: sources/gcc/gcc/m2/gm2-compiler/M2AsmUtil.def

## Purpose
This module provides name-mangling utilities that turn compiler symbols into assembly-facing fully qualified names.

## Important APIs/Data Structures
There are two exported procedures and no exported state. `GetFullSymName` returns a symbol name, possibly including module context, without a leading underscore. `GetFullScopeAsmName` returns a fully qualified scope-form name of the form described in the comments, combining module, inner-module, procedure, and symbol information. Both return `NameKey.Name`.

## Control Flow
Callers provide a symbol ID after symbol-table information is already available. The module then computes the desired externalized name form. There is no lifecycle API, so it behaves like a pure naming service from the caller's perspective.

## Dependencies
Its only explicit dependency is `NameKey.Name`, the string/key representation used for symbol names.

## Integration Points
This module is an integration seam between frontend symbol scoping and backend naming expectations. It likely feeds declaration, export, or debugging paths that need consistent assembler-visible names.

## Risks
Name mangling is easy to get subtly wrong. Collisions between nested scopes, discrepancies between underscore conventions, and disagreement with other name-producing utilities would surface as link or debug-symbol failures rather than parser errors.

## Test/Build Signals
Useful signals are stable mangling of nested scopes and repeatable output for the same symbol across passes. Build-time issues would likely show up indirectly in downstream code that expects exact external names.
