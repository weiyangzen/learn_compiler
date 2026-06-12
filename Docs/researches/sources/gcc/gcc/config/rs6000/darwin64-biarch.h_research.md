# Research: sources/gcc/gcc/config/rs6000/darwin64-biarch.h

## Purpose
This header configures a 64-bit Darwin PowerPC host toolchain that also supports a 32-bit multilib, making 64-bit mode the default while still honoring `-m32`.

## Important APIs/Data Structures
- `TARGET_DEFAULT` enables `MASK_POWERPC64`, `MASK_64BIT`, and common PowerPC optimization flags by default.
- `DARWIN_ARCH_SPEC` maps `%{m32:ppc;:ppc64}`.
- `DARWIN_SUBARCH_SPEC` is simplified to track `DARWIN_ARCH_SPEC`, reflecting the lack of meaningful subarch variation in the 64-bit path.
- `SUBTARGET_EXTRA_SPECS` re-exports Darwin arch/subarch specs and uses an empty `darwin_crt2` entry.

## Control Flow
The only control path is the `m32` conditional in the driver spec strings. Without `-m32`, the target stays in 64-bit mode and selects `ppc64`; with `-m32`, it switches to `ppc`.

## Dependencies
- The Darwin base layer from `darwin.h`.
- GCC driver spec handling for `m32` and the target-default bitmask definitions used by the backend.

## Integration Points
This header supplies the top-level defaults for 64-bit-biarch Darwin toolchains and directly affects driver defaults, code-generation mode, and which startup fragments are exposed through specs.

## Risks
- The forced 64-bit default is ABI-significant and can surprise consumers expecting historical 32-bit PowerPC Darwin behavior.
- The simplified `DARWIN_SUBARCH_SPEC` assumes only one relevant active 64-bit subarch path; if that assumption changes, the file becomes too coarse.

## Test/Build Signals
Signals include default 64-bit code generation without extra flags, correct `-m32` fallback, and successful multilib driver/link behavior for both Darwin ABIs.
