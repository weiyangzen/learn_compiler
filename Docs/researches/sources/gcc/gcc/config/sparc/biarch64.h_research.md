# Research: sources/gcc/gcc/config/sparc/biarch64.h

## Purpose
This header is a minimal configuration switch that marks a SPARC target as bi-arch capable, enabling support for both 32-bit and 64-bit modes in higher-level SPARC configuration headers.

## Important APIs/Data Structures
- Single feature macro `SPARC_BI_ARCH`.

## Control Flow
There is no runtime logic. Inclusion of this header alters subsequent preprocessor conditionals in other SPARC headers, allowing them to emit dual-ABI `CC1_SPEC`, linker spec, and multilib logic.

## Dependencies
It depends on the rest of the SPARC target configuration to interpret `SPARC_BI_ARCH`; by itself it does nothing.

## Integration Points
Headers such as `linux64.h`, `netbsd-elf.h`, and Solaris SPARC overlays branch on `SPARC_BI_ARCH` to select bi-architecture defaults and spec fragments.

## Risks
Because it is just a compile-time switch, misuse is architectural: including it in the wrong configuration can activate 32/64-bit paths that the surrounding runtime or multilib setup does not actually support.

## Test/Build Signals
The signal is indirect: successful multilib builds and correct acceptance of `-m32`/`-m64` in downstream SPARC target configurations show that this macro is wired correctly.
