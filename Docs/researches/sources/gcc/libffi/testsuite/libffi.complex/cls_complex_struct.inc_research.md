# Research: sources/gcc/libffi/testsuite/libffi.complex/cls_complex_struct.inc

## Purpose
Shared closure test body for a by-value struct containing two complex numbers, ensuring closures can receive aggregate complex payloads and preserve both members unchanged.

## Important APIs/Data Structures
- `Cs`: struct containing `_Complex T_C_TYPE x` and `_Complex T_C_TYPE y`.
- `closure_test_fn`: plain C helper that prints the struct and stores it into global `gc`.
- `closure_test_gn`: closure adapter that copies a `Cs` value from `args[0]` into `closure_test_fn`.
- `gc`: global sink used to verify that the closure and direct helper saw the same aggregate.

## Control Flow
1. Create an `ffi_type` descriptor for `Cs` using two complex elements.
2. Prepare a one-argument void-return CIF and bind `closure_test_gn` as a closure.
3. Call the closure with a by-value `Cs`, then call the plain helper directly, checking in both cases that `gc` matches the original argument.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and the complex-type macros from a wrapper include.
- Uses a global variable for post-call validation, which keeps the callback signature void-return and focused on argument reception.
- Requires libffi to marshal structs whose fields are themselves complex scalars.

## Integration Points
- Shared by the `cls_complex_struct_*` wrapper files for all three complex precisions.
- Bridges standalone complex tests and aligned-complex-struct tests by focusing on a pure complex aggregate.
- Compares closure behavior with a direct helper call inside the same file.

## Risks
- Aggregate complex passing is often ABI-specific; two complex members can be treated differently from one standalone complex argument.
- The file does not return the struct, so it isolates argument handling but not aggregate return classification.
- Global `gc` makes the test simple, but it assumes single-threaded execution.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "1.0,11.0i 2.0,22.0i\n" `.
- Contains DejaGNU directive `dg-output "1.0,11.0i 2.0,22.0i\n" `.
- Includes: `ffitest.h`, `complex.h`.
