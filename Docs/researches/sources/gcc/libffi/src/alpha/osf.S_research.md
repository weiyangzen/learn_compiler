# Research: sources/gcc/libffi/src/alpha/osf.S

## Purpose
This assembly file is the Alpha/OSF execution layer for libffi. It performs outbound calls using caller-prepared argument areas and implements closure entry/exit with Alpha-specific register save, callback invocation, and result reload logic.

## Important APIs/Data Structures
Primary entry points are `ffi_call_osf`, `ffi_closure_osf`, and `ffi_go_closure_osf`. It consumes the `ALPHA_ST_*` and `ALPHA_LD_*` codes from `internal.h` and uses `CLOSURE_FS` as the frame size for saved registers and floating-point state.

## Control Flow
`ffi_call_osf` saves frame state, loads the six potential integer and floating-point argument registers from the prepared argument block, deallocates the register area, calls the target function, then jumps through a store-code table to write the return value into the provided result buffer. The closure entries capture incoming registers in a va_list-like layout, load closure metadata, call `ffi_closure_osf_inner`, and finally jump through a load-code table to restore the proper Alpha return registers before returning to the original caller.

## Dependencies
It depends on `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, `internal.h`, and the C helpers in `src/alpha/ffi.c`. It also assumes Alpha assembler support for the selected instruction set and unwind directives.

## Integration Points
This file is tightly coupled to the C backend's argument packing and `ALPHA_FLAGS` encoding. The raw trampoline emitted by `ffi_prep_closure_loc` in `ffi.c` jumps into `ffi_closure_osf`, so closure correctness depends on both files staying in sync.

## Risks
The store/load jump tables are hand-packed and positional, so adding or reordering codes in `internal.h` would silently break returns. Float handling is subtle because Alpha passes some float values in widened register representations that the C layer and assembly layer must both understand.

## Test/Build Signals
Passing Alpha direct-call and closure tests for integer, float, double, complex, and structure returns are the key runtime signals. Successful assembly with unwind metadata enabled is the build-time signal.
