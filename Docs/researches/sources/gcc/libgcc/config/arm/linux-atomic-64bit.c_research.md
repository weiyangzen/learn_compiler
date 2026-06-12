# Research: sources/gcc/libgcc/config/arm/linux-atomic-64bit.c

## Purpose
This file implements 64-bit ARM EABI `__sync_*` atomic builtins for Linux kernels that provide the user-space `__kernel_cmpxchg64` helper but where the target CPU lacks inline `ldrexd/strexd`.

## Important APIs/data structures
- Kernel helper binding: `__kernel_cmpxchg64` at `0xffff0f60`.
- Kernel helper version probe: `__kernel_helper_version` at `0xffff0ffc`.
- Init hook: `__check_for_sync8_kernelhelper` installed in `.init_array`.
- Exported hidden atomics: `__sync_fetch_and_{add,sub,or,and,xor,nand}_8`, `__sync_{add,sub,or,and,xor,nand}_and_fetch_8`, `__sync_val_compare_and_swap_8`, `__sync_bool_compare_and_swap_8`, `__sync_lock_test_and_set_8`.
- Uses `long long` as the 64-bit atomic value type.

## Control flow
- Process startup runs `__check_for_sync8_kernelhelper` through `.init_array`; if the kernel helper version is below 5, the code writes an explanatory message to stderr and aborts.
- Fetch-and-op and op-and-fetch functions loop reading `*ptr`, computing a new value, and retrying `__kernel_cmpxchg64` until it succeeds.
- `__sync_val_compare_and_swap_8` repeatedly reloads the current value, early-returns if it does not match `oldval`, and otherwise retries the kernel compare-exchange until success.
- `__sync_bool_compare_and_swap_8` performs a single helper call and maps zero/nonzero status to `bool`.
- `__sync_lock_test_and_set_8` is a CAS loop that replaces the target with `val` and returns the previous value.

## Dependencies
- Depends on Linux ARM kernel user helper page semantics and fixed helper addresses.
- Uses only `write` and `abort` as startup-failure dependencies to stay viable very early in process initialization.
- Complements rather than replaces the 32-/16-/8-bit implementation in `linux-atomic.c`.

## Integration points
- GCC lowers 64-bit legacy `__sync_*` builtins to these libgcc helpers on ARM Linux configurations without native doubleword exclusive instructions.
- Hidden visibility keeps these as internal runtime support symbols rather than general public API.
- Startup kernel-version validation prevents silently incorrect execution on old kernels missing the required helper.

## Risks
- Hard-coded helper-page addresses and version assumptions are Linux-specific and kernel-contract-dependent.
- The implementation uses plain loads before CAS; correctness relies on the kernel helper providing the required atomicity.
- Failure path is intentionally abrupt and not recoverable, which is appropriate for runtime support but operationally severe.

## Test/build signals
- `.init_array` registration is a strong signal that load-time environment validation is part of the supported contract.
- Presence of the full `__sync_*_8` symbol family indicates this file is the 64-bit extension of the ARM Linux atomic runtime.
- Hidden visibility attributes show these functions are intended for compiler/runtime linkage, not user-facing headers.
