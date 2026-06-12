# Research: sources/gcc/gcc/config/mips/sdemtk.h

## Purpose
This header adapts MIPS SDE for the SDE C library rather than newlib. It focuses on preprocessor builtins, instruction-cache synchronization hooks, profiling sequence customization, and support for the `-mno-float` option.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()`: defines SDE-specific assertions and macros such as `__SDE_MIPS__`, plus deprecated compatibility macros `__mipsr2` and `__mipsfp64` where relevant.
- `CLEAR_INSN_CACHE`: in `IN_LIBGCC2` builds, maps to `mips_sync_icache`.
- `CACHE_FLUSH_FUNC "mips_sync_icache"`: names the library cache flush routine.
- `MIPS_ICACHE_SYNC(ADDR, SIZE)`: emits a library call to `mips_cache_flush_func` using `(address, size)` arguments.
- `FUNCTION_PROFILER(FILE, LABELNO)`: custom `_mcount` call sequence that handles static chain usage and MIPS16/non-MIPS16 calling differences.
- `MIPS_SAVE_REG_FOR_PROFILING_P(REGNO)`: only saves `$31` for profiling.
- `TARGET_SUPPORTS_NO_FLOAT 1`: enables support for `-mno-float`.

## Control flow
1. Preprocessor builtins emit SDE and endian/float-model markers based on current target predicates.
2. Cache-flush hooks route both libgcc and inline cache-sync needs to `mips_sync_icache`.
3. Profiling instrumentation uses a target-specific sequence:
   - disable `$at` clobbering constraints via asm switch helpers,
   - move static-chain state when needed,
   - move saved return address into the register expected by `_mcount`,
   - call `_mcount`,
   - restore static-chain state if necessary.
4. The target advertises `-mno-float` support for higher layers.

## Dependencies
- Depends on MIPS backend globals/helpers such as `ISA_MIPS32R2`, `TARGET_FLOAT64`, `TARGET_NO_FLOAT`, `TARGET_SOFT_FLOAT_ABI`, `mips_push_asm_switch`, `mips_pop_asm_switch`, `reg_names`, `cfun`, and `STATIC_CHAIN_REGNUM`.
- Assumes the SDE C library exports `mips_sync_icache` and `_mcount` with the conventions encoded here.
- Depends on libgcc and profiling hooks consulting these macros.

## Integration points
- OS/preprocessor integration for SDE user code.
- Runtime integration with the SDE C library via `mips_sync_icache` and `_mcount`.
- Profiling integration through GCC’s `FUNCTION_PROFILER` hook.
- Cache-management integration for trampolines and explicit icache sync operations.

## Risks
- The profiling sequence is ABI-sensitive and differs between MIPS16 and non-MIPS16; any register mistake can corrupt profiling or static-chain behavior.
- The deprecated compatibility macros are still emitted conditionally; removing them could break older SDE-targeted code.
- Cache sync expects `(address, size)` rather than `(begin, end)`, so confusing the calling convention would produce latent runtime errors.

## Test/build signals
- Preprocessing should show SDE macros matching target endianness and float mode.
- Libgcc builds should resolve `CLEAR_INSN_CACHE` against `mips_sync_icache`.
- `-pg` or equivalent profiling builds should emit the custom `_mcount` sequence and preserve `$31` as specified.
- `-mno-float` acceptance is an explicit build signal for this header’s policy.
