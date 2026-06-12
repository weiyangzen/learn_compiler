# Research: sources/gcc/libffi/src/cris/ffi.c

## Purpose
This file provides the CRIS SysV libffi backend in C. It prepares argument stacks for outbound calls, classifies return conventions, and builds CRIS closure trampolines that bridge assembly entry stubs to user-supplied closure callbacks.

## Important APIs/Data Structures
- `ffi_prep_args(char *stack, extended_cif *ecif)`: marshals arguments into the outgoing call frame and returns the total size consumed by large structs copied to stack spill space.
- `ffi_prep_cif_core(...)`: validates types, computes `cif->bytes`, and handles packed aggregate sizing.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: maps CRIS return behavior into `cif->flags`.
- `ffi_call(...)`: fills an `extended_cif` and dispatches through `ffi_call_SYSV`.
- `ffi_prep_closure_loc(...)`: copies the CRIS trampoline template and patches in the inner helper and closure pointer.
- `ffi_prep_closure_inner(void **params, ffi_closure *closure)`: decodes incoming register/stack arguments and invokes `closure->fun`.
- Key data: `ffi_cif`, `extended_cif`, `ffi_closure`, `ffi_type`, and the hidden trampoline template symbols exported by `sysv.S`.

## Control Flow
- `ffi_prep_cif_core` recursively materializes packed-struct sizes via `initialize_aggregate_packed_struct`, then computes stack bytes with CRIS-specific struct passing rules: structs up to 8 bytes are passed by value, larger structs are copied into stack scratch space and passed by pointer.
- `ffi_call` allocates a return buffer for struct returns when needed and calls the assembly helper with `ffi_prep_args`, `cif->bytes`, `cif->flags`, and the target function pointer.
- Closure setup stores `cif`, `fun`, and `user_data`, copies the template code, and patches the jump target plus closure context.
- At invocation time, `ffi_prep_closure_inner` reconstructs each argument location, switching from saved register copies to stack arguments once register capacity is exhausted, then calls the user closure and returns the 64-bit register result image expected by assembly.

## Dependencies
- Headers: `ffi.h`, `ffi_common.h`.
- Assembly companion: `ffi_call_SYSV`, `ffi_cris_trampoline_template`, and offset constants from `sources/gcc/libffi/src/cris/sysv.S`.
- Internal validation macros: `FFI_ASSERT`, `FFI_ASSERT_VALID_TYPE`, `ffi_type_test`, `FFI_ALIGN`.

## Integration Points
- `ffi_prep_cif_core` plugs into libffi's generic CIF-preparation path for CRIS.
- `ffi_call` and `ffi_call_SYSV` form the outbound call bridge.
- `ffi_prep_closure_loc` depends on executable closure memory from the generic closure allocator and on the assembly trampoline layout.

## Risks
- Large-struct handling depends on exact stack layout arithmetic (`4 * nargs + struct_count`), so ABI drift or wrong alignment assumptions would corrupt calls.
- The closure decoder assumes the register-save format produced by the trampoline template; C and assembly must stay perfectly synchronized.
- Return classification collapses many scalar cases to `FFI_TYPE_INT`, so mistakes would show up as register-width/sign-extension bugs rather than compile failures.

## Test/Build Signals
- The file is assert-heavy and validates recursive aggregate type descriptions.
- Successful builds require the CRIS assembly stub and target header to agree on trampoline sizes and ABI enum values.
- No local tests are embedded; practical signals are CRIS libffi call/closure tests, especially struct arguments and struct returns.
