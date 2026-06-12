# Research: sources/gcc/libffi/testsuite/libffi.closures/unwindtest.cc

## Purpose
C++ exception-propagation regression for libffi closures, checking that closure-generated code preserves unwind metadata both for a no-argument throwing callback and for a many-argument integer-returning callback that throws its computed result.

## Important APIs/Data Structures
- `closure_test_fn`: zero-argument closure target that immediately throws `9`.
- `closure_test_fn1`: many-argument closure target that reads sixteen mixed arguments from `args`, writes the computed sum into `resp`, prints the unpacked values, and throws that sum.
- `ffi_closure_alloc`, `ffi_prep_cif`, `ffi_prep_closure_loc`: used twice, once for a void-return closure and once for an `int`-return closure with userdata.

## Control Flow
1. Prepare a zero-argument void-return CIF, install `closure_test_fn`, call the generated entry point, and verify that C++ `catch` receives exception code `9`.
2. Reuse the closure object with a sixteen-argument CIF that mixes floats, shorts, ints, and a double plus userdata.
3. Call the generated entry point, catch the thrown computed result `255`, and confirm the printed unpacked arguments and completion banner.

## Dependencies
- Depends on `ffitest.h` and C++ exception support in the toolchain.
- Relies on correct unwind information emission for closure-generated machine code.
- Uses userdata and a wide mixed-argument list, which makes the second half sensitive to both marshaling and unwinding.

## Integration Points
- Directly tests a feature normal C ABI conformance tests do not cover: stack unwinding through dynamically generated closure trampolines.
- Uses the same closure allocation API that language runtimes rely on when exposing callbacks to native code.
- Covers both a trivial throwing closure and a data-dependent throwing closure that also writes a return value before throwing.

## Risks
- A backend can marshal arguments correctly yet still fail this file if it emits bad unwind info for closures.
- C++ unwinding behavior depends on toolchain support as well as libffi code generation, so failures may be target- and compiler-specific.
- The second half intentionally stresses argument decoding, userdata propagation, and unwinding at the same time, which can complicate diagnosis.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "part one OK" `.
- Contains DejaGNU directive `dg-output "\n1 2 3 4 127 5 6 8 9 10 11 12 13 19 21 1 3: 255" `.
- Contains DejaGNU directive `dg-output "\npart two OK" `.
- Includes: `ffitest.h`.
