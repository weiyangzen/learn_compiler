# Research: sources/gcc/libffi/testsuite/libffi.complex/cls_align_complex.inc

## Purpose
Shared complex-number closure/call test body for a struct that sandwiches `_Complex T_C_TYPE` between two bytes, explicitly exercising alignment-sensitive aggregate passing and return.

## Important APIs/Data Structures
- `cls_struct_align`: `{ unsigned char a; _Complex T_C_TYPE b; unsigned char c; }`, chosen to expose padding around a complex field.
- `cls_struct_align_fn`: adds two such structs field-wise and returns the aggregate.
- `cls_struct_align_gn`: closure shim that reconstructs two aligned complex structs from `args` and writes the result into `resp`.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: macros supplied by a variant-specific `complex_defs_*.inc` include.

## Control Flow
1. Build an `ffi_type` descriptor for `cls_struct_align` with byte, complex, byte elements in order.
2. Invoke `cls_struct_align_fn` through `ffi_call`, print the inputs and the returned aggregate, and verify the post-call `res:` line.
3. Prepare a closure with the same CIF and call it as a native function pointer to re-check alignment-sensitive aggregate handling.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a type-parameterization include that defines the concrete complex type macros.
- Relies on libffi support for complex scalars embedded inside structs, not only standalone complex arguments.
- Formatting uses `T_CONV` so float-based variants print through `double` safely.

## Integration Points
- Serves as the shared implementation behind the `double`, `float`, and `long double` wrapper files.
- Targets ABI classification of padded structs containing complex members, which is a common backend trouble spot.
- Verifies both by-value argument passing and struct return for the same aligned layout.

## Risks
- Alignment or padding mistakes around the complex field can corrupt either the leading/trailing bytes or the complex value.
- Complex-number ABI rules differ across targets, so embedded-complex structs are often more fragile than plain scalar structs.
- The wrapper files rely entirely on macro substitution; a bad `complex_defs_*` binding changes the whole instantiated test.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "12 4951,7i 127 1 9320,1i 13: 13 14271,8i 140" `.
- Contains DejaGNU directive `dg-output "\nres: 13 14271,8i 140" `.
- Contains DejaGNU directive `dg-output "\n12 4951,7i 127 1 9320,1i 13: 13 14271,8i 140" `.
- Contains DejaGNU directive `dg-output "\nres: 13 14271,8i 140" `.
- Includes: `ffitest.h`, `complex.h`.
