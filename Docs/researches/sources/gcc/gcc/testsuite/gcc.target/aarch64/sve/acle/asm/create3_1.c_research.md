# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/create3_1.c

## Purpose
This file verifies `svcreate3_*` lowering for three-register tuple construction. The point is not arithmetic; it is register packing. The test checks that GCC returns tuple objects by arranging incoming SVE registers into the expected multi-register result layout across many lane types. vector tuple coverage across integer, floating-point, bf16, and mf8 tuple types without an explicit predicate-tuple section

## Important APIs/Data Structures
The important structures are the tuple ACLE types produced by `svcreate3_*` and the helper macros `TEST_CREATE` and, where present, `TEST_CREATE_B`. The file covers tuples for integer, floating-point, bf16, and mf8 vectors, and it uses explicit source-register choices to stress register ordering and aliasing.

## Control Flow
The file is a flat list of constructor tests. Each function takes N vector or predicate inputs, returns the tuple object, and relies on an assembly comment that either permits some move reordering or intentionally avoids pinning down a single exact sequence when code generation is naturally flexible. The lack of algorithmic branching is intentional: every function isolates one register-packing shape.

## Dependencies
The only source include is `test_sve_acle.h`, and assembly verification is handled by the file-level `check-function-bodies` directive. No extra architecture options are required, since the test is about generic SVE tuple construction rather than a feature subset such as bf16.

## Integration Points
This file integrates with GCC's handling of multi-register SVE tuple return values, overloaded intrinsic resolution, and predicate register packing where applicable. This file does not add a separate predicate-tuple section, so the focus stays on vector tuples only.

## Risks
These tests are sensitive to backend move ordering and tuple ABI conventions. Regressions can show up as unnecessary copies, wrong register order, or overly rigid regexes that reject a valid but reordered sequence. Files with predicate tuples are especially exposed because predicate packing is often more awkward than vector packing.

## Test/Build Signals
The build signal is the final `check-function-bodies` pass against each constructor comment. The comments themselves encode where the test expects a specific move ordering and where it deliberately accepts looser output.

