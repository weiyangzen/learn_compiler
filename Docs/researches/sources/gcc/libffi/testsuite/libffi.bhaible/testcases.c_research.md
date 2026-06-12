# Research: sources/gcc/libffi/testsuite/libffi.bhaible/testcases.c

## Purpose
Signature catalog for the BHAIBLE tests. It defines the structs, globals, and concrete functions that stress ABI corner cases across direct calls, `ffi_call`, and generated closures.

## Important APIs/Data Structures
- Data types range from scalar wrappers (`Char`, `Short`, `Int`, `Float`, `Double`) to composite structs (`A`, `B`, `J`, `K`, `L`, `T`, `X`, `Size1`...`Size16`).
- Global fixture values such as `i1`..`i16`, `f1`..`f24`, `d1`..`d17`, `J1`, `K1`, `L1`, and string constants drive deterministic test cases.
- Function families cover:
  - scalar calls: `v_v`, `i_i16`, `f_f24`, `d_d16`
  - mixed signatures: `d_iidd`, `ll_iiilli`, `us_cdcd`
  - struct returns and arguments: `S1_v`..`S16_v`, `I_III`, `J_JiJ`, `X_BcdB`
  - register/stack spill probes: `l_l0K`..`l_l6K`, `f_f17l3L`, `d_d17l3L`, `ll_l2ll`..`ll_l7ll`, `d_l2d`..`d_l7d`

## Control Flow
- Each function prints its received arguments to `out`, flushes, computes a simple deterministic result, and returns it.
- There is no top-level `main`; the file is textually included by the call and callback harnesses so those drivers can reuse the same function bodies and globals.

## Dependencies
- Standard I/O.
- Optional ABI calling-convention attributes through `ABI_ATTR`, `__STDCALL__`, `__THISCALL__`, `__FASTCALL__`, and `__MSABI__`.
- A global `FILE *out` sink that the including translation unit initializes.

## Integration Points
- `test-call.c` uses these functions as direct-call and `ffi_call` targets.
- `test-callback.c` wraps the same functions inside closure simulator trampolines.
- The function catalog intentionally tracks ABI pain points that libffi has historically gotten wrong.

## Risks
- Many expectations depend on exact printing and global mutable fixture state.
- Some tests are crafted around empirical ABI properties, such as the number of argument registers, so portability comes from exposing differences rather than hiding them.
- The signed-char warning near `c2` documents a past undefined-behavior issue already worked around in the fixtures.

## Test/Build Signals
- The file's breadth is itself the signal: it is the central corpus behind the BHAIBLE ABI suite.
- Comments explicitly tie several function families to difficult ABI boundaries such as split register/stack passing and small-structure returns.
