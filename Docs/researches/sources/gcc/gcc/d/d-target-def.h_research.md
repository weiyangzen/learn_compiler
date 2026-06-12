# Research: sources/gcc/gcc/d/d-target-def.h

## Purpose
This header is the glue layer that supplies default-initializer machinery for the D target hook vector. It does not declare hooks itself; it pulls in the GCC hook-definition macros and the D-specific hook defaults.

## Important APIs/data structures
- Includes `d/d-target-hooks-def.h`: default hook implementations for the D front end.
- Includes `tree.h` and `hooks.h`: GCC types and hook macro support.
- Intended to be consumed alongside `d-target.def` when constructing `gcc_targetdm`.

## Control flow
There is no runtime control flow. The file exists for compile-time assembly of the target hook structure by making sure the right macro environment and default definitions are visible to includers.

## Dependencies
- GCC hook framework in `hooks.h`.
- GCC tree types from `tree.h`.
- D front end default hook definitions in `d-target-hooks-def.h`.

## Integration points
- Sits between `d-target.def` and the target-specific code that instantiates `struct gcc_targetdm`.
- Lets back ends inherit a stable default behavior for D target hooks without duplicating boilerplate.

## Risks
- This file is small but configuration-sensitive: if the include order or macro expectations in the hook framework change, the generated hook vector can break subtly.
- Missing or incompatible defaults in `d-target-hooks-def.h` would surface here during compilation.

## Test/build signals
- Build success of target hook instantiation is the direct signal.
- Failures typically appear as macro-expansion errors or missing hook initializer symbols during D front-end compilation.
