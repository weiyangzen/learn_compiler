# Research: sources/gcc/libffi/src/pa/ffi64.c

## Purpose
This file is the 64-bit PA-RISC `libffi` implementation for the PA64 HP-UX ABI. It handles 64-bit slot packing, large and small structure returns, call dispatch, closure argument reconstruction, and PA64 trampoline setup.

## Important APIs/Data Structures
- `ffi_prep_args_pa64(UINT64 *stack, extended_cif *ecif, unsigned bytes)`: writes 64-bit argument slots and primes `fr4`-`fr11`.
- `ffi_size_stack_pa64(ffi_cif *cif)`: computes the custom PA64 stack size with 16-byte alignment rules for large structs and long doubles.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: assigns PA64 return flags, including negative values for small struct sizes up to 16 bytes.
- `ffi_call(...)`: allocates aligned large-struct return storage and calls `ffi_call_pa64`.
- `ffi_closure_inner_pa64(...)`: reconstructs closure arguments and writes back scalar/FP/small-struct results.
- `ffi_prep_closure_loc(...)`: emits a function-descriptor-style trampoline for `ffi_closure_pa64`.

## Control Flow
`ffi_prep_cif_machdep` first selects the return convention, then `ffi_size_stack_pa64` computes the argument frame. During an outbound call, `ffi_prep_args_pa64` walks arguments slot-by-slot, widening small integers to 64 bits, aligning large structs on 16-byte boundaries, and loading eligible FP arguments into `fr4`-`fr11`. Closures reverse that mapping in `ffi_closure_inner_pa64`, including Linux-style recovery of indirect FP arguments from registers, then dispatch the user callback and rewrite the outgoing result image based on `cif->flags`.

## Dependencies
- `ffi.h`, `ffi_common.h`, `stdlib.h`, `stdio.h`.
- Inline PA64 FP load/store helpers.
- External assembly symbols `ffi_call_pa64` and `ffi_closure_pa64`.

## Integration Points
- Shares small-struct return flag conventions with `pa/ffitarget.h`.
- Must stay synchronized with the PA64 jump table and closure entry sequence in `hpux64.S`.
- Uses HP-UX function descriptor layout when building trampolines.

## Risks
- Return handling spans up to 128 bits in registers, so incorrect sign/size assumptions can corrupt long double or medium-size struct results.
- Argument and struct alignment rules differ from PA32 and are encoded manually.
- The code writes results back through mixed stack and FP-register conventions; regressions will show up first in closure tests.

## Test/Build Signals
- Only valid when `cif->abi == FFI_PA64`.
- The file allocates 16-byte-aligned storage for large struct/complex returns, which is a concrete sign that alignment-sensitive tests matter.
- Negative small-struct flags must match assembly jump-table entries exactly, so return-value tests across sizes 1-16 are especially valuable.
