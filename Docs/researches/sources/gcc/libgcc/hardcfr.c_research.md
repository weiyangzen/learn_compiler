# Research: sources/gcc/libgcc/hardcfr.c

## Purpose
Implements the runtime verifier for GCC's hardened control-flow redundancy instrumentation. Instrumented functions record visited basic blocks; this runtime checks that the observed path is consistent with the compiler-generated CFG encoding and traps on mismatch.

## Important APIs/data structures
- Exported entry point: `__hardcfr_check(size_t blocks, vword const *visited, vword const *cfg)`.
- Compact bitset and CFG helpers: `block2mask`, `visited_p`, `excess_bits_set_p`, `next_pair`, `consume_seq`, `check_seq`.
- `vword` is a target-sized unsigned mode chosen from `QI/HI/SI` according to `__CHAR_BIT__`.
- Optional diagnostics via `__hardcfr_debug_cfg` and `__hardcfr_check_fail`.

## Control flow
`__hardcfr_check` walks blocks in order. For each visited block it validates that at least one predecessor mask and one successor mask match the `visited` bitmap; for unvisited blocks it just skips the encoded predecessor/successor sequences. After all blocks, it verifies that no bits beyond `blocks` are set. Any failure routes to `__hardcfr_check_fail`, which either prints detailed diagnostics when `HARDCFR_VERBOSE_FAIL` is enabled or immediately calls `__builtin_trap()`.

## Dependencies
- Only standard headers `<stddef.h>` and `<stdbool.h>`.
- Must stay synchronized with GCC's CFG encoder in `gcc/gimple-harden-control-flow.cc`.
- Uses compiler builtins like `__builtin_return_address`, `__builtin_printf`, and `__builtin_trap`.

## Integration points
- Called by compiler-inserted hard-CFR epilogues.
- Encoded CFG data and visited bitmaps are produced by the GCC instrumentation pass, not this runtime.

## Risks
- The format contract with the compiler pass is strict; any encoding drift breaks validation.
- The checker intentionally traps, so false positives are catastrophic.
- Verbose mode adds debug output and may affect observability or code size.

## Test/build signals
- Build signal is successful compilation with hard-CFR support and matching mode definitions.
- Runtime signal is absence of traps on valid executions and immediate trap on tampered or inconsistent paths.
- The `-fno-harden-control-flow-redundancy` optimization pragma avoids recursive self-instrumentation.
