# Research: sources/gcc/gcc/m2/gm2-gcc/m2decl.def

## Purpose
`m2decl.def` is the Modula-2 definition-module contract for the declaration-building layer implemented in `m2decl.cc`. It advertises how gm2’s Modula-2 code can request GCC decl trees, constants, strings, parameters, and function declarations.

## Important APIs/data structures
- Declares the full declaration-building surface:
  - module constructor helpers,
  - bit-width queries,
  - integer/string constant constructors,
  - variable/constant declaration routines,
  - function start/end and parameter builders,
  - literal-number parsing,
  - decl-context query.
- Imports `ADDRESS`, `tree`, `location_t`, and `ConstCharStar`, showing the interface is primarily foreign-function plumbing rather than a Modula-2-native abstraction.

## Control flow
- The `.def` file contains no executable behavior.
- Its documentation implies a staged workflow for function creation: start declaration, add parameters, end declaration.
- For variables and constants, the comments define scope expectations that the C++ implementation must enforce.

## Dependencies
- Imports types from `SYSTEM`, `gcctypes`, and `CDataTypes`.
- Depends on the C-side symbol names exposed by `m2decl.h`.

## Integration points
- Used by Modula-2 parts of the compiler to emit declarations into GCC trees.
- Serves as the ABI bridge for runtime-scaffolding helpers and target-property queries such as word and bitset width.

## Risks
- The interface contains `RememberVariables`, but there is no matching declaration in `m2decl.h` or implementation in `m2decl.cc` within the allowed file set. That looks like stale API surface.
- The two disabled M2LINK helpers still appear in both `.def` and `.h`, but the corresponding code in `m2decl.cc` is under `#if 0`; this is another interface/implementation drift point.
- Because the interface exposes mutable declaration-building phases, call-order misuse from Modula-2 code can corrupt function signatures.

## Test/build signals
- No tests are embedded here.
- Build correctness depends on `.def` staying synchronized with `m2decl.h` and the C symbol naming convention expected by gm2’s module binder.
