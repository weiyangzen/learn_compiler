# Research: sources/gcc/gcc/testsuite/gcc.dg/combine-subregs.c

## Purpose
Runtime regression ensuring combine does not create an invalid subreg-based compare that accidentally compares full registers instead of the intended low part.

## Important APIs/Data Structures
Defined functions: `foo`. These tests care more about generated RTL than source-level APIs; the functions are tiny carriers for patterns like equality-negation, masked low-part compare, and `(~a) >> shift` idioms.

## Control Flow
`main` feeds a crafted 64-bit state and 32-bit last value into `compare`. If combine accidentally compares full-register state instead of the intended masked low 32 bits, `foo` aborts or `compare` returns the wrong value.

## Dependencies
Headers: `<stdint.h>, <stdlib.h>`. Primary DejaGnu controls: `dg-do run { target { stdint_types, dg-options "-O2"`. Backend-oriented files depend on architecture filters or data-model predicates so the expected RTL shape is stable enough for dump scanning.

## Integration Points
Integrates with RTL combine and target-specific lowering. The user-visible artifact is not a return value but a recognizable RTL fragment or the absence of a miscompile on a carefully chosen runtime input.

## Risks
These are backend regression sentinels. Small RTL canonicalization changes can expose latent combine bugs or force benign textual differences that require synchronized test updates.

## Test/Build Signals
Runs as an executable test. Key options: `dg-options "-O2"`. Runtime success requires `compare` to return zero and avoid the defensive `foo` abort path.
