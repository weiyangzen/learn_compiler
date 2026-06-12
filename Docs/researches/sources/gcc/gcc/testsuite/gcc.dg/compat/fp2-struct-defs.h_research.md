# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/fp2-struct-defs.h

## Purpose
Defines reusable mixed floating-point aggregate types for ABI compatibility tests that exercise combinations of `float`, `double`, and `long double` members.

## Important APIs/Data Structures
Locally defined aggregate types include `Sfd`, `Sfl`, `Sdf`, `Sdl`, `Slf`, `Sld`, `Sfdl`, `Sfld`, `Sdfl`, `Sdlf`.

## Control Flow
There is no runtime control flow here. The file contributes a catalog of typedefs that other TUs include before generating initializer, checker, and call wrappers.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `fp2-struct` test family, not a standalone executable test.

## Risks
Extended floating-point formats are especially fragile because front ends and back ends may disagree about size, padding, or register class selection.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
