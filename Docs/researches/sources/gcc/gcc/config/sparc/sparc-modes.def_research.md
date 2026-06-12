# Research: sources/gcc/gcc/config/sparc/sparc-modes.def

## Purpose
This file declares extra machine modes used by the SPARC backend beyond GCC's generic set, including quad-precision float, wide integer return modes, specialized condition-code modes, and vector modes.

## Important APIs/Data Structures
- Mode definitions `FLOAT_MODE (TF, ...)` and `INT_MODE (OI, ...)`.
- Condition-code modes `CCX`, `CCNZ`, `CCXNZ`, `CCC`, `CCXC`, `CCV`, `CCXV`, `CCFP`, and `CCFPE`.
- Vector mode declarations for several integer vector widths.

## Control Flow
There is no runtime control flow. GCC's mode-generation machinery reads this file at build time to synthesize enum values, predicates, and support tables used by the backend and machine description.

## Dependencies
It depends on GCC's `modes.def` generation framework and on SPARC backend semantics that interpret each CC mode differently during comparison and branching.

## Integration Points
Backend code referenced from `sparc-protos.h`, machine descriptions, and compare/branch emitters rely on these generated modes to represent integer, floating-point, and vector conditions correctly.

## Risks
Mode definitions are foundational: changing size, format, or available CC modes can invalidate machine descriptions and silently alter compare semantics. The condition-code comments show that multiple modes encode subtle flag subsets.

## Test/Build Signals
Build-time mode generation must succeed, and backend tests that exercise integer, FP, branch, and vector instructions indirectly validate these definitions. Failures often appear as MD compile errors or mismatched branch patterns.
