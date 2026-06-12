# Research: sources/gcc/gcc/m2/gm2-compiler/M2Code.def

## Purpose
This module is the high-level coordinator that turns frontend quadruples into optimized GCC-facing code, either for the whole unit or for a single scope block.

## Important APIs/Data Structures
The API surface is deliberately tiny: `Code` performs global code generation and optimization, while `CodeBlock(scope: WORD)` handles one scope and also declares the types and procedures needed for that block.

## Control Flow
The intended control flow is two-tiered. A driver can invoke `Code` for the whole compilation unit, or invoke `CodeBlock` for a particular scope while relying on it to both optimize quads locally and emit declarations and code for that scope.

## Dependencies
The only explicit dependency is `SYSTEM.WORD` for scope identifiers.

## Integration Points
This module is the orchestration boundary between frontend optimization, declaration emission, and GCC tree generation. It likely sequences work from modules such as `M2BasicBlock`, `M2GCCDeclare`, and `M2GenGCC` without exposing those details here.

## Risks
The interface hides a lot of ordering assumptions behind two entry points. Any regression in the sequence of declaration, optimization, and emission can affect large parts of the frontend while remaining invisible at the type-signature level.

## Test/Build Signals
Primary signals are successful end-to-end code generation and correct per-scope emission when `CodeBlock` is used independently. Build issues are unlikely to be local; failures here would normally surface as broken codegen pipelines.
