# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vfmax-vfmin.c

## Purpose
This test validates lowering of `fmin`/`fmax` and `fminf`/`fmaxf` loops to vector min/max instructions for both 128-bit and 256-bit widths.

## Important APIs/Data Structures
- Macro `T(OP)` derives the scalar element type from the builtin.
- Macro `TEST(OP, LEN)` generates one function per builtin/width pair.
- Expected instruction families include `vfmin/vfmax` and `xvfmin/xvfmax` for `.d` and `.s`.

## Control Flow
- Each generated function loops over `LEN / sizeof(type)` elements and stores the builtin result to `dest[i]`.
- GCC should vectorize to LSX for 16-byte spans and LASX for 32-byte spans.

## Dependencies
- Builtin min/max functions.
- `-O2 -mtune=la464 -mlasx`.

## Integration Points
- Tests floating-point builtin lowering across multiple vector widths in one source.
- Covers both scalar type families and ABI widths commonly used by the backend.

## Risks
- The file checks instruction presence but not the exact NaN-handling runtime behavior.
- Tuning and optimization changes could affect vectorization decisions.

## Test/Build Signals
- Positive assembler scans for `vfmin/vfmax` and `xvfmin/xvfmax` in both single and double precision.
- Compile-only.
