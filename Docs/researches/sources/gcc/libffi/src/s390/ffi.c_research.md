# Research: sources/gcc/libffi/src/s390/ffi.c

## Purpose
This file is the S/390 libffi backend. It computes ABI-specific stack frames, classifies struct and complex argument/return handling, marshals calls into a `call_frame`, decodes closure arguments, and emits closure trampolines.

## Important APIs/data structures
- `struct call_frame`: packed outgoing frame containing GPR argument area, GPR save area, and FPR argument area.
- `ffi_check_struct_type(ffi_type *arg)`: classifies register-passable structs by size and scalar element kind.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: computes return flags and total stack bytes.
- `ffi_call_int(...)`, `ffi_call(...)`, `ffi_call_go(...)`
- `ffi_closure_helper_SYSV(...)`
- `ffi_prep_closure_loc(...)`
- `ffi_prep_go_closure(...)`
- `ffi_tramp_arch(...)` when static trampolines are enabled.

## Control flow
`ffi_prep_cif_machdep` first chooses a return class using `FFI390_RET_*` constants. Structs and complex values generally return through a hidden pointer, while floats and doubles return in FPR0 and integer-like types return in GPR2 (plus GPR3 for 64-bit returns on 31-bit systems). It then scans arguments, rewriting long double and struct handling through `ffi_check_struct_type`, counting GPR/FPR consumption, reserving overflow stack slots, and accumulating extra scratch space for by-value struct copies that will actually be passed by reference.

`ffi_call_int` allocates a single block containing overflow arguments, temporary struct-copy storage, a `call_frame`, and optional dummy return storage. It writes a hidden return pointer when needed, copies each argument either into GPR/FPR save areas or the overflow region, materializes by-reference struct copies in descending scratch space, and then calls `ffi_call_SYSV`.

`ffi_closure_helper_SYSV` reverses that process. It constructs `avalue` pointers by walking saved GPRs, saved FPRs, and overflow slots while respecting 31-bit versus 64-bit register-pair rules, big-endian sub-word placement, and by-reference struct/complex passing. After invoking the user callback, it writes the result back into saved GPR/FPR return registers or leaves hidden-pointer returns untouched.

`ffi_prep_closure_loc` either binds a static trampoline slot or copies a short inline instruction template into `closure->tramp`, then patches in the closure address and `ffi_closure_SYSV`. `ffi_prep_go_closure` simply points the Go closure trampoline field at `ffi_go_closure_SYSV`.

## Dependencies
- Public/libffi headers plus `stdint.h`.
- Local `internal.h` for return-class and trampoline constants.
- `<tramp.h>` for static trampoline helpers.
- Assembly partner: `s390/sysv.S`.

## Integration points
- `cif->flags` encodes the exact return-table index used by `ffi_call_SYSV`.
- `call_frame` field layout is shared with the assembly glue.
- Static trampoline support is coupled to `ffi_tramp_is_present`, `ffi_tramp_set_parms`, and the assembly `trampoline_code_table`.

## Risks
- 31-bit versus 64-bit register-pair handling is subtle for both arguments and returns.
- Struct classification compresses some single-element structs into scalar register classes; changes here affect both call and closure paths.
- By-reference struct copies are placed in descending scratch space; off-by-one alignment bugs would surface as corrupted large arguments.

## Test/build signals
- The file explicitly supports complex types, Go closures, and static trampolines.
- Separate `__s390x__` branches cover both word sizes.
- The many comments around frame layout and register usage are strong signals that the C/assembly contract is intentionally rigid.
