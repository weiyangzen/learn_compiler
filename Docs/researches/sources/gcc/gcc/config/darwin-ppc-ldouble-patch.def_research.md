# Research: sources/gcc/gcc/config/darwin-ppc-ldouble-patch.def

## Purpose
Provides the declarative builtin list used by the PowerPC Darwin backend to rename long-double-related builtins with a `$LDBL128` assembler suffix when the platform ABI requires 128-bit `long double` compatibility shims.

## Important APIs/Data Structures
- The file is a pure macro data list, not standalone code.
- `PATCH_BUILTIN(...)`: marks always-patched builtins.
- `PATCH_BUILTIN_NO64(...)`: marks builtins patched only for non-64-bit targets.
- `PATCH_BUILTIN_VARIADIC(...)`: marks variadic builtins patched only under additional version gating.
- Entries cover long-double math, complex math, formatting, and scanning builtins.

## Control Flow
There is no local control flow. The including file (`darwin.cc`) defines the `PATCH_BUILTIN*` macros with concrete behavior, then includes this `.def` file so each line expands into a function call or conditional patch statement.

## Dependencies
- Depends entirely on the inclusion context in `darwin.cc`.
- Assumes builtin enum names such as `BUILT_IN_ACOSL` and `BUILT_IN_PRINTF` exist in GCC's builtin registry.

## Integration Points
- Consumed only by `darwin_patch_builtins()` in the PowerPC Darwin backend.
- Lets the backend keep the patch list data separate from the patching algorithm.

## Risks
- Because it is data-only, correctness depends on the surrounding macro definitions being consistent.
- Missing or stale builtin names would fail at compile time.
- The list encodes ABI policy implicitly; adding/removing entries changes symbol renaming behavior across the PPC Darwin port.

## Test/Build Signals
- No tests or code execute directly from this file.
- Signals come from successful compilation of the PPC Darwin backend and correct linker-visible builtin symbol names when 128-bit `long double` patching is enabled.
