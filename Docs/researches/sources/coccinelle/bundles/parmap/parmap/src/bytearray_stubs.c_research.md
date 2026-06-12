# Research: sources/coccinelle/bundles/parmap/parmap/src/bytearray_stubs.c

## Purpose
Implements the C-side primitives that back Parmap's bytearray marshaling and block-copy operations on OCaml bigarrays and float arrays.

## Important APIs/Data Structures
- Marshaling primitives: `ml_marshal_to_bigarray`, `ml_marshal_to_bigarray_buffer`, `ml_unmarshal_from_bigarray`.
- Copy helpers for strings and float arrays.
- Macros `Array_data` and `Floatarray_data` compute raw data pointers from bigarray structures.

## Control Flow
The stubs either call OCaml runtime serialization helpers (`caml_output_value_to_malloc`, `caml_input_value_from_block`) or perform `memcpy` between OCaml strings/float arrays and bigarray storage.

## Dependencies
Depends on OCaml runtime headers `caml/intext.h` and `caml/bigarray.h`, plus `string.h`.

## Integration Points
These stubs are the low-level implementation behind the bytearray abstraction used by Parmap for efficient shared-memory transport and float-array handling.

## Risks
The code assumes correct offsets, lengths, and element sizes from OCaml callers. It also manipulates mutable string memory in a way that depends on OCaml runtime conventions and must stay aligned with the wrapper code.

## Test/Build Signals
Build success requires C stub compilation and linkage against the OCaml runtime. Runtime validation comes indirectly from Parmap operations that marshal values or move float data without corruption or crashes.
