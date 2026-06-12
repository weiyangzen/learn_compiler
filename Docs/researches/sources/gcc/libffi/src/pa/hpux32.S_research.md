# Research: sources/gcc/libffi/src/pa/hpux32.S

## Purpose
This assembly file is the HP-UX 32-bit PA-RISC low-level call and closure implementation. It allocates the PA frame, invokes the C argument packer, loads register arguments, dispatches through HP-UX dynamic-call conventions, and materializes return values via a jump table.

## Important APIs/Data Structures
- `ffi_call_pa32`
- `ffi_closure_pa32`
- Large return-value jump table keyed by adjusted `cif->flags`
- DWARF/EH frame data under `_GLOBAL__F_ffi_call_pa32`

## Control Flow
`ffi_call_pa32` saves state, constructs a temporary frame for `ffi_prep_args_pa32`, restores the prepared argument area as the active call frame, loads `arg0`-`arg3`, and calls the target through `$$dyncall`. After the call it reloads `flags` and `rvalue`, shifts the flag range from `[-8, 15]` to jump-table indices, and stores the return value according to scalar, FP, 64-bit, or small-struct cases. `ffi_closure_pa32` stores the four incoming argument registers into the caller frame, pulls the closure pointer from `%r19`, calls `ffi_closure_inner_pa32`, then returns using the values written back into the saved argument slots.

## Dependencies
- Includes `fficonfig.h` and `ffi.h` in assembly mode.
- Imports `ffi_prep_args_pa32` and `ffi_closure_inner_pa32`.
- Uses HP-UX millicode entry `$$dyncall`.

## Integration Points
- Must stay aligned with the return flag encoding in `pa/ffi.c`.
- Closure entry relies on the trampoline passing the closure pointer in `%r19`.
- EH frame metadata integrates this hand-written assembly with unwinding/debugging.

## Risks
- The jump table stores byte-exact small-struct results; any flag drift breaks specific struct sizes.
- HP-UX call linkage and millicode use are platform-specific and easy to break when refactoring generic PA logic.
- Closure return values are passed back through saved stack slots, so C and assembly must agree on exact offsets.

## Test/Build Signals
- Exported unwind metadata is a signal that unwinding correctness matters, not just raw calls.
- The presence of both call and closure entry points means architecture tests should cover outbound and inbound FFI paths on HP-UX PA32.
