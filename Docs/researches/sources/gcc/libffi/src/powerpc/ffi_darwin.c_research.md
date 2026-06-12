# Research: sources/gcc/libffi/src/powerpc/ffi_darwin.c

## Purpose
This file implements the PowerPC Darwin and AIX `libffi` backend. It computes ABI-correct aggregate sizes, prepares argument stacks and FP save areas, classifies return conventions, dispatches calls to assembly, and builds Darwin/AIX closure trampolines.

## Important APIs/Data Structures
- `ffi_prep_args(extended_cif *ecif, unsigned long *stack)`: serializes arguments for Darwin/AIX call stubs.
- Darwin64 struct helpers: `darwin64_scan_struct_for_floats`, `darwin64_struct_ret_by_value_p`, `darwin64_pass_struct_by_value`, `darwin64_struct_floats_to_mem`.
- Aggregate layout fixups: `darwin_adjust_aggregate_sizes`, `aix_adjust_aggregate_sizes`.
- `ffi_prep_cif_machdep(ffi_cif *cif)`: computes `cif->bytes` and flag bits consumed by assembly.
- `ffi_call`, `ffi_call_go`
- `ffi_prep_closure_loc`, `ffi_prep_go_closure`
- `ffi_closure_helper_DARWIN`, `ffi_go_closure_helper_DARWIN`
- Cache helpers `flush_icache`, `flush_range`

## Control Flow
Preparation starts with ABI-specific structure-size correction because generic `libffi` layout is not sufficient for Darwin/AIX PowerPC aggregates. `ffi_prep_cif_machdep` then computes return policy flags and total frame size, including GPR/FPR usage and by-reference struct returns. `ffi_call` builds `extended_cif` and forwards to either `ffi_call_AIX` or `ffi_call_DARWIN`. Closure calls arrive through assembly, which saves GPR/FPR state and invokes `ffi_closure_helper_common`; that helper reconstructs `avalue`, handles by-reference struct returns, rematerializes Darwin64 embedded-float struct state from FPRs, calls the user closure, and returns the `ffi_type *` so assembly can perform final return-value promotion.

## Dependencies
- `ffi.h`, `ffi_common.h`, `stdlib.h`.
- Assembly symbols `ffi_call_AIX`, `ffi_call_DARWIN`, `ffi_closure_ASM`, and optional Go closure entries.
- Platform cache-coherency instructions for Darwin trampoline invalidation.

## Integration Points
- Flags defined locally are consumed directly by Darwin/AIX assembly through condition-register bits.
- Trampoline generation differs by ABI: Darwin writes machine code and flushes the I-cache, while AIX fills a function descriptor using `ffi_closure_ASM`.
- The closure helper relies on stack layouts documented in comments and implemented in `darwin_closure.S` and `aix_closure.S`.

## Risks
- Darwin64 struct rules are unusually complex because register returns and argument passing depend on embedded floating-point fields and exact size thresholds.
- Aggregate-size fixups mutate `ffi_type` metadata recursively; mistakes can desynchronize call-side and closure-side interpretations.
- Trampoline and cache-flush code is platform-specific and fragile under toolchain or ABI changes.

## Test/Build Signals
- The file contains many ABI branches (`FFI_DARWIN`, `FFI_AIX`, 32-bit vs 64-bit), so coverage must span multiple platform combinations.
- Closure tests are especially valuable because the helper reconstructs mixed GPR/FPR struct arguments and return paths.
- Cache flush helpers indicate runtime-generated code is expected and must be exercised, not just compiled.
