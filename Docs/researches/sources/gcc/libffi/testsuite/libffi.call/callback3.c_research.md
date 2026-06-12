# Research: sources/gcc/libffi/testsuite/libffi.call/callback3.c

## Purpose
Another nested-struct callback regression that moves a byte field into the leading nested struct. This stresses padding and alignment at the front of the aggregate.

## Important APIs/Data Structures
- `test_structure_12` contains `struct { unsigned char c; double d; } s1`, `double s[2]`, and `unsigned char c2`.
- Separate libffi descriptors model the leading mixed nested struct and the two-double substructure.
- Callback side effect is tracked through global `i`.

## Control Flow
- Builds libffi type descriptors for the nested mixed struct, the inner two-double block, and the outer struct.
- Prepares the CIF, populates input values, invokes `ffi_call`, then checks each nested field, both doubles, trailing byte, callback count, and libffi-computed size.

## Dependencies
- `ffitest.h`, libffi struct marshalling, and heap allocation.

## Integration Points
- Complements `callback2.c` by forcing padding inside the first nested field rather than after it.
- Exercises a case where byte/double ordering inside a nested struct can change ABI classification.

## Risks
- The leading `unsigned char` followed by `double` is a classic padding-sensitive layout.
- Exact floating-point comparisons assume no transformation beyond `+1`.

## Test/Build Signals
- Uses verbose stdout plus `CHECK` assertions for both semantic result and computed struct size.
- Failure usually indicates either nested-struct layout mismatch or callback argument/result corruption.
