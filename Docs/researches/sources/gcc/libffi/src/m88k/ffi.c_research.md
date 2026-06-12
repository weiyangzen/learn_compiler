# Research: sources/gcc/libffi/src/m88k/ffi.c

## Purpose
Implements the OpenBSD/m88k libffi backend. It prepares outbound argument/register images, classifies returns, decodes incoming closure arguments, and emits raw closure trampolines.

## Important APIs/data structures
- `ffi_prep_args(void *stack, extended_cif *ecif)`: splits arguments between the first eight integer registers and stack slots following OpenBSD’s m88k ABI rules.
- `CIF_FLAGS_INT` / `CIF_FLAGS_DINT`: compact return-classification flags.
- `ffi_prep_cif_machdep`, `ffi_call`: prepare calls and invoke `ffi_call_OBSD`.
- `ffi_prep_closure_args_OBSD`, `ffi_closure_OBSD_inner`: rebuild `avalue` for closures.
- `ffi_prep_closure_loc(...)`: emits a five-instruction trampoline and flushes instruction cache.

## Control flow
`ffi_call` prepares `extended_cif`, allocates memory-return storage for large structs, and calls `ffi_call_OBSD`. `ffi_prep_args` decides register vs stack placement using size, alignment, and struct rules, with 64-bit values aligned to even register pairs. Closures invert that logic in `ffi_prep_closure_args_OBSD`, then `ffi_closure_OBSD_inner` invokes the user callback and returns a simple flag so assembly can reload either one or two result registers.

## Dependencies
Depends on `ffi.h`, `ffi_common.h`, `alloca`, `unistd.h`, and assembly symbols `ffi_call_OBSD`, `ffi_closure_OBSD`, `ffi_closure_struct_OBSD`, and `ffi_cacheflush_OBSD`.

## Integration points
Paired with `sources/gcc/libffi/src/m88k/obsd.S` and `ffitarget.h`. The code is explicitly tuned to OpenBSD/m88k compiler behavior rather than generic 88BCS variants.

## Risks
The source comments note ABI drift across historical OpenBSD versions and non-OpenBSD systems. Struct-register eligibility is narrow and easy to misclassify. Trampolines are hand-assembled instruction words with explicit cache flush requirements.

## Test/build signals
Unsupported ABIs assert immediately. Runtime confidence requires OpenBSD/m88k call and closure tests, especially for 64-bit alignment, stack/register crossover, and struct return modes.
