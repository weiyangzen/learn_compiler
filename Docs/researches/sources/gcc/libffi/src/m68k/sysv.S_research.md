# Research: sources/gcc/libffi/src/m68k/sysv.S

## Purpose
Supplies Motorola 68K assembly glue for outbound calls and closures, including FP-register returns, pointer returns, signed subword normalization, and a dedicated closure path for memory-return structs.

## Important APIs/data structures
- `ffi_call_SYSV`: loads outgoing arguments and stores results according to `CIF_FLAGS_*`.
- `ffi_closure_SYSV`: generic closure entry using `ffi_closure_SYSV_inner`.
- `ffi_closure_struct_SYSV`: special entry for closures returning via caller-provided memory.
- Return labels such as `retfloat`, `retdouble`, `retpointer`, `retsint8`, and closure-side `.Lcls_*` handlers.

## Control flow
`ffi_call_SYSV` creates a frame, reserves argument space, calls `ffi_prep_args`, passes any hidden struct-return pointer in `%a1`, then calls the target and branches through flag tests to store the return in memory. `ffi_closure_SYSV` and `ffi_closure_struct_SYSV` capture incoming state, call `ffi_closure_SYSV_inner`, and then decode the returned flags to restore either data registers, address registers, or FP registers before returning to the original caller.

## Dependencies
Includes `fficonfig.h` and `ffi.h`. Relies on the flag bitmap defined in `sources/gcc/libffi/src/m68k/ffi.c`, optional PIC/PLT variants, and OS/compiler-specific FP support macros.

## Integration points
This is the execution half of the m68k port. It must stay in lockstep with the C trampoline setup, cache flush size, and small-struct return classifications.

## Risks
The code supports many build variants: PIC vs non-PIC, multiple Unix-like environments, old 68000 vs later chips, and optional 68881 FP hardware. Small return-type decoding is branch-dense and highly sensitive to flag numbering and stack-frame offsets.

## Test/build signals
Assembler support for CFI and target conditionals is required. Runtime coverage should include FP/no-FP builds, struct-return closures, pointer returns, and signed 8/16-bit return normalization.
