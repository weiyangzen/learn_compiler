# Research: sources/gcc/libffi/src/nios2/ffi.c

## Purpose
This file implements the Nios II SYSV calling convention for `libffi`: stack sizing, argument packing, call dispatch, closure decoding, and closure trampoline synthesis.

## Important APIs/Data Structures
- `ffi_prep_cif_machdep(ffi_cif *cif)`: enforces a minimum 16-byte parameter block and 4-byte stack alignment.
- `ffi_prep_args(char *stack, extended_cif *ecif)`: writes the hidden large-struct return pointer, aligns each argument, and widens small integers.
- `ffi_call(...)`: invokes `ffi_call_sysv`, then copies the returned `r2/r3` pair into the user buffer according to `cif->rtype->size`.
- `ffi_closure_helper(...)`: reparses the stacked argument image and calls `closure->fun`.
- `ffi_prep_closure_loc(...)`: emits a 7-instruction trampoline and flushes instruction/data caches.

## Control Flow
Outbound calls begin in `ffi_call`, which decides whether a struct return is "big" (`size > 8`) and therefore caller-allocated by hidden pointer. `ffi_call_sysv` allocates the parameter block, calls `ffi_prep_args`, moves the first 16 bytes into `r4`-`r7`, and invokes the target. Inbound closures arrive through `ffi_closure_sysv`, which spills register arguments onto the stack and forwards a contiguous block to `ffi_closure_helper`.

## Dependencies
- `ffi.h`, `ffi_common.h`, `alloca`, `memcpy`.
- External assembly hooks `ffi_call_sysv` and `ffi_closure_sysv`.
- Nios II cache management instructions (`flushd`, `flushi`, `flushp`) embedded in trampoline setup.

## Integration Points
- Shares ABI constants with `nios2/ffitarget.h`.
- The trampoline hardcodes addresses of `ffi_closure_sysv`, `ffi_closure_helper`, and the closure object.
- Core `libffi` callers depend on correct 64-bit result extraction from `r2`/`r3`.

## Risks
- Alignment logic is ABI-sensitive; mistakes corrupt both stack arguments and closure decoding.
- Small aggregates are copied inline while large struct returns are pointer-based, so threshold mismatches are dangerous.
- The trampoline is position-sensitive machine code; incorrect immediate encoding or skipped cache flushes would produce stale or invalid closures.

## Test/Build Signals
- Correct builds should support `FFI_SYSV` only.
- Cache-flush assembly in `ffi_prep_closure_loc` is a strong signal that runtime closure tests are required on real hardware or an accurate simulator.
- The file uses assertions for unsupported types, but most ABI regressions would appear as calling-convention misbehavior in `libffi` tests.
