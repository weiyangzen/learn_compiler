# Research: sources/gcc/libffi/src/xtensa/sysv.S

## Purpose
This assembly file implements the Xtensa low-level call stub, cache-flush helper, trampoline template, and closure entry point for libffi. It performs the ABI-sensitive stack/register manipulation required by the Xtensa SYSV backend.

## Important APIs/data structures
- `ffi_call_SYSV`: foreign-call entry stub.
- `ffi_cacheflush`: instruction/data cache flush helper used after patching copied trampolines.
- `ffi_trampoline`: code template copied into closure trampolines.
- `ffi_closure_SYSV`: closure entry point that forwards to `ffi_closure_SYSV_inner`.
- Compile-time checks that `FFI_TYPE_*` numbering matches expectations in `ffi.h`.

## Control flow
`ffi_call_SYSV` creates a temporary frame, moves the stack pointer to a new outgoing argument area, calls `ffi_prep_args`, loads up to six arguments into `a10`-`a15`, calls the target, and stores return values into the result buffer according to the flag code. Struct returns up to 16 bytes are copied from registers; smaller scalar returns dispatch through a small table of width-specific stores.

`ffi_cacheflush` walks an address range in 4-byte steps and invalidates/writebacks caches when the target configuration defines them. `ffi_trampoline` is a compact template copied into closure memory; it reserves a frame sized to hold spilled register arguments and result space, loads a patched function pointer from an embedded word, and calls it. `ffi_closure_SYSV` restores the closure pointer from the synthetic return address convention, spills register arguments, calls `ffi_closure_SYSV_inner`, reloads up to four return registers, and sign-extends narrow integer returns.

## Dependencies
- Includes `<fficonfig.h>` and `<ffi.h>`.
- Calls `ffi_prep_args` and `ffi_closure_SYSV_inner` from `xtensa/ffi.c`.
- Depends on Xtensa cache instructions and the ABI constants in `xtensa/ffitarget.h`.

## Integration points
`xtensa/ffi.c` copies `ffi_trampoline` into `closure->tramp`, patches word offset 8 with `ffi_closure_SYSV`, and flushes caches by calling `ffi_cacheflush`. The save-area sizing comment in `ffi_trampoline` explicitly states it must remain synchronized with `ffi_closure_SYSV_inner`.

## Risks
This file is strongly coupled to exact type ID numbering, as enforced by the `#error` guard near the top. The copied trampoline is another delicate point: any instruction-size drift changes the closure-pointer arithmetic and patch offsets. Cache-flush correctness is essential for runtime safety.

## Test/build signals
Useful signals include the compile-time type-ID assertion, successful cache-instruction assembly for the target configuration, and passing Xtensa call/closure tests. The narrow-return sign-extension cases are especially important because assembly, not C, enforces them here.
