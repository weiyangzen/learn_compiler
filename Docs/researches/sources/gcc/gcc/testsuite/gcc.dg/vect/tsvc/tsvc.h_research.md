# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/tsvc/tsvc.h

## Purpose
Defines the TSVC support layer: aligned global arrays, initialization helpers, checksum logic, expected-result tables, and the `run` wrapper that turns each TSVC kernel into a self-checking GCC vectorization testcase.

## Important APIs/Data Structures
- Core entry points are `init`, `initialise_arrays`, `calc_checksum`, `get_expected_result`, `run`, and `dummy`, which allocate aligned storage, select dataset presets by kernel name, compare results against recorded checksums, and keep loop bodies live for optimization testing.
- Important shared data structures are `struct args_t`, the aligned one-dimensional arrays `x`, `a`, `b`, `c`, `d`, `e`, the aligned matrices `aa`, `bb`, `cc`, `tt`, the flat backing buffer `flat_2d_array`, the index array `indx`, and the heap-backed pointer `xx`.

## Control Flow
- Initialization flows through `init()` and `initialise_arrays()`, which allocate aligned buffers and choose dataset presets by matching the kernel name string against a long `strcmp` chain.
- Execution then funnels through `run()`: it calls the supplied kernel, fetches the expected checksum with `get_expected_result()`, compares via `is_checksum_same()`, and aborts or prints regeneration hints when the checksum contract is violated.

## Dependencies
- Direct includes are `<stdio.h>`, `<stdlib.h>`, `<malloc.h>`, `<sys/time.h>`, `<string.h>`, `<math.h>`.

## Integration Points
- Every `vect-tsvc-*.c` file in this subset includes `tsvc.h`, so its globals, initialization routines, checksum tables, and `run()` wrapper are the integration spine for the TSVC mini-suite.
- Because the header carries both declarations and definitions under `#pragma GCC optimize "-fno-tree-vectorize"`, it deliberately keeps helper code out of the vectorizer spotlight while leaving the benchmark kernels exposed.

## Risks
- Alignment assumptions are part of the scenario. Changes in peeling, versioning, or unaligned-access legalization can invalidate dump expectations even if code generation stays correct.
- The header centralizes expected checksums and initialization recipes. A wrong preset or checksum entry can make many TSVC kernels fail at once and can be mistaken for a vectorizer regression.

## Test/Build Signals
- The absence of `dg-do compile` means DejaGnu uses the default executable test flow for this source.
- The file also contains a scalar correctness signal: explicit `abort()` checks, `memcmp` against a reference array, or TSVC checksum validation through `run()`.
