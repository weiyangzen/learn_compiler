# Research: sources/gcc/gcc/config/rs6000/darwin32-biarch.h

## Purpose
This header adjusts the Darwin PowerPC target for a 32-bit host toolchain that also supports a 64-bit multilib.

## Important APIs/Data Structures
- `DARWIN_ARCH_SPEC` switches the default arch spec to `%{m64:ppc64;:ppc}`.
- `DARWIN_SUBARCH_SPEC` preserves the 32-bit CPU mapping table but forces `ppc64` when `-m64` is active.
- `SUBTARGET_EXTRA_SPECS` re-exports the Darwin arch and crt spec fragments with the biarch-aware substitutions.

## Control Flow
Behavior is entirely spec-driven. The `m64` option selects the 64-bit arch/subarch string; otherwise the original 32-bit CPU-to-subarch mapping remains active.

## Dependencies
- Base Darwin definitions from `darwin.h`.
- GCC driver spec expansion for `%{m64:...}` and `mcpu=...` option mapping.

## Integration Points
This file layers on top of `darwin.h` to give the driver the right `-arch`/subarch strings when one compiler installation targets both 32-bit and 64-bit Darwin PowerPC environments.

## Risks
- Spec drift from `darwin.h` can produce mismatched arch and subarch behavior.
- Because the file is pure spec text, errors only show up when inspecting emitted driver commands or during assembler/linker invocation.

## Test/Build Signals
Key signals are correct driver expansion for `-m64`, unchanged 32-bit CPU mapping without `-m64`, and successful multilib builds selecting the intended Darwin arch names.
