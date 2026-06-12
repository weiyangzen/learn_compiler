# Research: sources/gcc/libffi/src/sh64/sysv.S

## Purpose
This assembly file implements the SH64 foreign-call bridge and closure entry/return logic for the SHmedia ABI.

## Important APIs/data structures
- Entry points:
  - `ffi_call_SYSV`
  - `ffi_closure_SYSV`
- External helpers:
  - `ffi_prep_args`
  - `ffi_closure_helper_SYSV`
- Input metadata:
  - `flags` in one register for return type
  - `flags2` in another register for argument register classes
- Local dispatch helpers:
  - `.L_pass_d`, `.L_pop_d_tbl`
  - `.L_pass_f`, `.L_pop_f_tbl`
  - `.L_pass_i`, `.L_pop_i_tbl`
  - `.L_ret_*`
  - `.L_case_*`

## Control flow
`ffi_call_SYSV` saves preserved state, allocates the requested argument frame plus local scratch, and invokes `ffi_prep_args`. It then iterates through the compact argument-class encoding in `flags2`, popping outgoing values from the prepared stack image into integer or floating-point registers through small computed dispatch tables. Once registers and stack are ready, it calls the target function.

After the target returns, the routine uses `flags` to choose how to store the result from integer registers or floating-point registers into the caller's result buffer. Integer, 64-bit, float, double, and subword returns each have dedicated labels.

`ffi_closure_SYSV` saves incoming FP and integer argument registers into a synthetic frame, calls `ffi_closure_helper_SYSV` with pointers to the result area plus saved integer and FP blocks, and then jumps through a small return-type table to reload the appropriate ABI return registers from the result area before returning. The file also emits `.eh_frame` data for both entry points.

## Dependencies
- `fficonfig.h`, `ffi.h`, optional `<machine/asm.h>`.
- SH64 backend logic from `sh64/ffi.c`.

## Integration points
- The argument-load loops are driven by `flags2` produced in `ffi_prep_cif_machdep`.
- The closure helper returns raw `FFI_TYPE_*` values that index the closure return table.
- The trampoline emitted by `ffi_prep_closure_loc` expects this entry to accept the closure pointer in the architecture-specific way shown in the trampoline comments.

## Risks
- The assembly is tightly coupled to the encoded two-bit-per-argument scheme in `flags2`.
- SH64 floating-point register pairing is represented implicitly by the pop tables and helper logic, making maintenance error-prone.
- Offsets are reflected in both execution logic and unwinding metadata, so local layout changes have wide impact.

## Test/build signals
- The presence of both integer and FP pop tables indicates mixed-argument tests are especially valuable.
- `.eh_frame` emission means debugger/unwinder compatibility matters.
- Closure return tables cover all supported result classes, including subword integer cases.
