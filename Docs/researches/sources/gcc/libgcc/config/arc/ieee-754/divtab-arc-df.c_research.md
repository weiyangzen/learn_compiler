# Research: sources/gcc/libgcc/config/arc/ieee-754/divtab-arc-df.c

## Purpose
Generates the coefficient table used by ARC double-precision reciprocal-seed division code. It is an offline helper program, not a runtime libgcc component.

## Important APIs/Data Structures
Defines a global `merr` tracker, the helper function `err(long double a0, long double a1, long double x)`, and a `main` routine that emits `.long` directives. Its key data structures are the Taylor coefficient array `T[5]` and polynomial basis matrix `P[5][5]`.

## Control Flow
`main` iterates over 64 subintervals in `[1,2)`, constructs a modified Chebyshev-like basis, reduces the Taylor series into that basis, quantizes coefficients into a packed 32-bit table entry, optionally checks approximation error, and prints one `.long` per interval. `err` evaluates one candidate seed through a Newton-Raphson refinement and tracks worst observed error.

## Dependencies
Uses standard C library functionality such as `printf`, `memset`, `sqrt`, and `log`, though headers are expected to be supplied by the surrounding build context. It is conceptually coupled to `divdf3.S` and its variant copies that embed the emitted table.

## Integration Points
This source documents and regenerates the hard-coded `.Ldivtab` data used by the ARC double-precision divide assembly files. It is a maintenance tool for developers adjusting seed quality, not an object that runtime code links against.

## Risks
The source has ad hoc numeric experimentation style and no explicit headers in-file, so standalone builds depend on external compilation context. Since the runtime assembly embeds literal table values, the tool and the checked-in assembly can drift unless regeneration is disciplined.

## Test/Build Signals
The internal `err` checks print when approximation error exceeds the desired bound, which is the clearest built-in quality signal. A practical verification loop is to regenerate the table and diff it against the literals in the relevant `divdf3.S` variants, then run soft-float divide regression tests.
