# Research: sources/gcc/libffi/src/ia64/unix.S

## Purpose
Provides IA-64 assembly glue for outbound calls and inbound closures. It loads saved argument images into IA-64 GP/FP registers, performs the branch, and dispatches return values according to the flag protocol defined in C.

## Important APIs/data structures
- `ffi_call_unix`: assembly entry used by `ffi_call`.
- `ffi_closure_unix`: closure entry that spills all incoming registers and calls `ffi_closure_unix_inner`.
- Jump-table label families `.Lst_*` and `.Lld_*`: encode outbound and closure return-value materialization paths for scalars, small structs, and HFAs.
- `FRAME_SIZE`: fixed closure spill frame containing FP regs, GP regs, and return scratch space.

## Control flow
`ffi_call_unix` shares the caller’s frame, loads FP and GP argument registers from `struct ia64_args`, deallocates the register-save area, calls the target function via its function descriptor, then jumps through a return-type table to store results into `rvalue`. `ffi_closure_unix` performs the inverse: it spills all incoming registers into a local frame, calls `ffi_closure_unix_inner`, then reloads return registers or FP results from the temporary result area using another dispatch table.

## Dependencies
Includes `fficonfig.h`, `ffi.h`, and `ia64_flags.h`. Calls `memcpy` for small-struct writeback and the C helper `ffi_closure_unix_inner`.

## Integration points
This file is tightly coupled to `sources/gcc/libffi/src/ia64/ffi.c`, especially `struct ia64_args`, flag encodings, and closure descriptor layout. It also depends on platform-specific assembler behavior for HP-UX conditionals and unwind directives.

## Risks
The jump-table protocol is brittle: any flag mismatch or frame-layout drift corrupts returns. The file also mixes ABI details for ILP32, LP64, HP-UX, and different floating formats, so maintenance errors can be architecture-specific and hard to reproduce.

## Test/build signals
Assembler support for IA-64 directives, spills, and descriptors is mandatory. Successful runtime validation requires call/closure tests covering FP arguments, HFAs, long double, small structs, and variadics.
