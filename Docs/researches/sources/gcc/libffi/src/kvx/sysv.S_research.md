# Research: sources/gcc/libffi/src/kvx/sysv.S

## Purpose
Implements the KVX assembly call stub used by libffi to allocate the outgoing frame, let C populate the argument image, call the target function, and apply post-call integer extension rules.

## Important APIs/data structures
- `ffi_call_SYSV`: sole exported function in this file.
- `.Ltable` and labels `1` through `6`: jump-table entries for sign/zero extension of byte, halfword, and word returns.

## Control flow
The stub saves callee state, allocates the requested stack area, calls `ffi_prep_args`, reloads up to twelve argument registers from the prepared image, copies the struct-return pointer into `r15` when needed, and performs `icall` on the target function pointer. After the call it optionally jumps through `.Ltable` using the `kvx_intext_method` selector to normalize small integer returns before restoring registers and returning.

## Dependencies
Includes `fficonfig.h`, `ffi.h`, `ffi_cfi.h`, and `kvx/asm.h`. It is driven by arguments produced by `sources/gcc/libffi/src/kvx/ffi.c`.

## Integration points
Directly serves `ffi_call` in the KVX C backend. The register-slot layout must match `REG_ARGS_SIZE` and the stack image emitted by `ffi_prep_args`.

## Risks
The call stub assumes the C side always allocates and populates a full register area, even for shorter argument lists. Any mismatch in return-extension selector values or struct-return register usage will produce silent corruption.

## Test/build signals
Requires KVX assembler support and correct CFI handling. Runtime confidence comes from call tests that cover small integer returns, multi-register returns, and large struct returns.
