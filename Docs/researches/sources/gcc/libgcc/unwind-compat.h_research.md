# Research: sources/gcc/libgcc/unwind-compat.h

## Purpose
This header centralizes tiny assembler-based compatibility helpers used by libgcc’s libunwind interop layer. It does not implement unwinding itself; it standardizes symbol-version and alias declarations for wrapper sources.

## Important APIs/Data Structures
- `symver(name, version)` emits a `.symver` assembler directive to publish `name@version`.
- `alias(name)` creates a `__libunwind<name>` alias symbol for the exported function using GCC’s `alias` attribute.
- No structs or runtime data structures are declared here.

## Control Flow
- There is no runtime control flow. The header only affects symbol emission during compilation and linking.
- `symver` is consumed by compatibility wrapper sources after function definitions.
- `alias` is used where libgcc wants a second symbol name pointing at the same implementation.

## Dependencies
- Assumes a toolchain that accepts inline assembler `.symver`.
- Assumes GCC-compatible `__typeof` and `__attribute__((alias))` support.

## Integration Points
- Included by `unwind-compat.c`, `unwind-dw2-fde-compat.c`, and other compatibility shims.
- Forms part of the build-time contract between libgcc and libunwind-enabled shared builds.

## Risks
- This header is assembler and compiler feature sensitive; unsupported assemblers or non-GCC compilers can break the compatibility layer.
- Misuse of `alias` can create symbol name mismatches that are hard to diagnose because the failure appears at link/load time rather than in C type checking.

## Test/Build Signals
- The clearest validation signal is successful compilation/linking of versioned unwind symbols.
- Post-build inspection with symbol-version tools should show the expected `GCC_*` versions and alias relationships.
