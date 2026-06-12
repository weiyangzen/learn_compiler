# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct10.c

## Purpose
Tests a more irregular nested aggregate where `B` starts with a byte, embeds `A`, and ends with an extra `unsigned int`, forcing libffi to preserve field order and padding when both passing and returning the struct by value.

## Important APIs/Data Structures
- `A`: `{ unsigned long long a; unsigned char b; }` leaf aggregate.
- `B`: parent struct with leading `y`, nested `A x`, and trailing `unsigned int z`; this layout adds both prefix and suffix scalar pressure.
- `C`: extra struct argument whose fields are folded into the returned `B`.
- `B_fn`/`B_gn`: native and closure implementations that verify `z` contributes to the numeric result even though the returned `B` resets `z` to zero.

## Control Flow
1. Construct `ffi_type` metadata for `A`, `B`, and `C`, making `B` explicitly list the leading byte, nested `A`, and trailing `unsigned int`.
2. Execute the native helper via `ffi_call` and confirm that the computed `x.a` field includes both `b3.z` and `b4.d` contributions.
3. Run the same signature through the generated closure and confirm the same printed output and field checks.

## Dependencies
- Depends on `ffitest.h` and the libffi closure APIs.
- Relies on correct nested-struct padding decisions around a leading byte and trailing `unsigned int`.
- Uses `ffi_type_uint64`, `ffi_type_uchar`, and `ffi_type_uint` to mirror the concrete C layout.

## Integration Points
- Targets backends that flatten or split small structs with internal padding incorrectly.
- Ensures return-value reconstruction remains correct even when an input-only field like `z` affects computation but is not preserved in the returned aggregate.
- Complements the simpler nested-struct files by adding a nontrivial parent layout.

## Risks
- If libffi misplaces the trailing `unsigned int z`, the arithmetic in `result.x.a` will be wrong even when the rest of the struct appears valid.
- The parent struct has a more ABI-sensitive shape than the earlier nested tests, especially on targets with special small-aggregate packing rules.
- Closure unpacking must keep the same field and argument ordering as the CIF; otherwise the failure can look like a backend bug.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "1 7 12 127 99 255 2 9: 270 242 143" `.
- Contains DejaGNU directive `dg-output "\n1 7 12 127 99 255 2 9: 270 242 143" `.
- Includes: `ffitest.h`.
