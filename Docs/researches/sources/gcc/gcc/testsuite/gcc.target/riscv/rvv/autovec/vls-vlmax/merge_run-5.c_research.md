# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge_run-5.c

## Purpose
This runtime test validates small-vector merge behavior from the unlisted `merge-5.c` helper set. It checks that alternating-lane merges still work correctly when the vector sizes are near the lower end of RVV fixed-length coverage.

## Important APIs/Data Structures
It uses compact vector types `vnx8qi`, `vnx8uqi`, `vnx4hi`, `vnx4uhi`, `vnx2si`, `vnx2usi`, `vnx4hf`, and `vnx2sf`. The opaque APIs are `merge0` through `merge7`, each writing to an output vector passed by pointer.

## Control Flow
`main` initializes two literal source vectors and one literal expected vector per type. After each `merge*` call, a short loop compares each lane and aborts immediately if the implementation fails to alternate source lanes as expected.

## Dependencies
The file source-includes `merge-5.c`, which supplies the actual merge functions but is not in the allowed list. It also depends on GCC vector syntax, `__builtin_abort`, and dejagnu run directives with `-O3 -mrvv-vector-bits=zvl`.

## Integration Points
This file complements larger merge tests by proving the same idiom on very small vectors, where lowering choices and edge conditions often differ. It feeds directly into the GCC RVV testsuite's run phase.

## Risks
The behavior of the merge functions is inferred only from call sites and expectations because their definitions are out of scope. Small-vector tests are valuable because code generators sometimes special-case these widths, so regressions can hide here even if larger cases pass.

## Test/Build Signals
The `dg-do run` directive makes this an execution test rather than an assembly scan. Success requires all lane checks to pass for signed integers, unsigned integers, and small floating-point vectors.
