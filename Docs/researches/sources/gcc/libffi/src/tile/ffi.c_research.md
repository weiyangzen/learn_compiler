# Research: sources/gcc/libffi/src/tile/ffi.c

## Purpose
This file is the TILE libffi backend. It ensures enough outbound storage for the ten argument/return registers, marshals arguments into register and stack arrays, calls the TILE assembly helper, emits closure trampolines, and reconstructs closure arguments/results.

## Important APIs/data structures
- `ffi_prep_cif_machdep`
- `assign_to_ffi_arg`
- `ffi_call`
- `ffi_prep_closure_loc`
- `ffi_closure_tile_inner`
- External assembly/runtime hooks:
  - `ffi_call_tile`
  - `ffi_closure_tile`
  - `ffi_template_tramp_tile`
- Important constant: `NUM_ARG_REGS 10`

## Control flow
`ffi_prep_cif_machdep` ensures `cif->bytes` is at least large enough to hold all ten argument registers, because the same buffer also doubles as return-register scratch space. It sets `cif->flags` to `FFI_TYPE_STRUCT` when the return value is larger than the register file can hold and therefore must be passed back indirectly.

`assign_to_ffi_arg` is the core scalar/aggregate packer. It widens small integers, sign-extends 32-bit values when the ABI requires it, copies 64-bit integers/doubles directly, copies structs as raw words, and optionally chooses register-friendly encodings for floats on TILE-Gx.

`ffi_call` allocates one contiguous argument buffer, splits it into the first ten register slots and the overflow stack region, and inserts a hidden return pointer when large structs return indirectly. It then iterates through arguments, preserving even-register alignment for doubleword values on non-Gx targets and preventing structs from being split across the register/stack boundary. After `ffi_call_tile` returns, any by-value result is decoded back out of the register array with `assign_to_ffi_arg`.

`ffi_prep_closure_loc` emits architecture-specific trampoline bundles. On TILE-Gx it synthesizes the smallest sequence of immediate-load operations that can materialize both the closure pointer and `ffi_closure_tile`; on TILEPro it emits a PC-relative long-jump bundle. It then invalidates the icache.

`ffi_closure_tile_inner` is entered from assembly with two register banks: one holding incoming arguments and one reserved for outgoing return registers. It walks arguments in register/stack order with the same alignment and no-splitting rules as `ffi_call`, constructs `avalue`, chooses between hidden-pointer and in-register return handling, invokes the user callback, and canonicalizes non-struct return values back into the outgoing register bank.

## Dependencies
- Public headers plus `stdint.h`, `unistd.h`.
- TILE architecture headers: `arch/abi.h`, `arch/icache.h`, `arch/opcode.h`.
- Assembly/runtime helpers for calls and closures.

## Integration points
- Shares packing rules between outgoing calls and closure decoding to preserve ABI symmetry.
- Closure trampoline emission depends directly on architecture opcode constructors from `<arch/opcode.h>`.
- `invalidate_icache` and `getpagesize()` are part of the runtime code-generation path.

## Risks
- TILE-Gx and TILEPro use materially different argument-slot sizes and trampoline strategies; changes must be architecture-aware.
- The no-splitting rule for structs across registers and stack is enforced manually and is easy to regress.
- `assign_to_ffi_arg` is used in both encode and decode directions, so signedness or width mistakes affect both calls and callbacks.

## Test/build signals
- The file has explicit TILE-Gx versus TILEPro branches and LP64-sensitive trampoline sizing.
- Closure logic uses a two-bank register array, so callback tests should validate both argument intake and return-value write-back.
- Runtime-generated code paths rely on architecture cache invalidation helpers, which is a strong signal for execution-based closure tests.
