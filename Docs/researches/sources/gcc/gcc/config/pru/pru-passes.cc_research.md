# Research: sources/gcc/gcc/config/pru/pru-passes.cc

## Purpose
This file implements PRU-specific validation passes. One pass enforces TI ABI compatibility across declarations and GIMPLE bodies; the other validates constraints required by the PRU minimal runtime (`-minrt`).

## Important APIs/Data Structures
- `pass_data_pru_tiabi_check` and `pass_data_pru_minrt_check`.
- Pass classes:
  - `pass_pru_tiabi_check : simple_ipa_opt_pass`
  - `pass_pru_minrt_check : gimple_opt_pass`
- Key helpers:
  - `check_type_tiabi_compatibility`
  - `check_function_decl`
  - `check_op_callback`
- Factories: `make_pru_tiabi_check`, `make_pru_minrt_check`.

## Control Flow
- `pass_pru_tiabi_check::gate` runs only when `pru_current_abi == PRU_ABI_TI`.
- Its `execute` phase scans all symbols, validates declaration types, then walks every GIMPLE statement in every function body to catch forbidden function pointers, bit-fields, and oversized returns.
- `pass_pru_minrt_check::gate` runs only when `TARGET_MINRT` is enabled.
- Its `execute` phase inspects each function; for `main`, it rejects arguments and, when optimization supplies the needed CFG analysis, rejects returning `main`.

## Dependencies
- Uses GCC IPA/GIMPLE infrastructure: symbol tables, cgraph, basic blocks, gimple iterators, and `walk_gimple_stmt`.
- Depends on PRU helpers such as `pru_return_in_memory`.
- Registered into the pass pipeline via `pru-passes.def`.

## Integration Points
- Sits on the validation side of the PRU backend rather than code emission.
- Emits target-specific diagnostics early enough to stop unsupported ABI/runtime constructs.
- Tied directly to command-line modes `-mabi=ti` and `-minrt`.

## Risks
- The TI ABI pass memoizes visited types; comments note that shared function-pointer type nodes can suppress duplicate diagnostics, which is acceptable but subtle.
- The minrt non-return check depends on optimization level, so diagnostics are intentionally incomplete at `-O0`.
- Because these passes are validation-only, stale assumptions can reject valid code or miss unsupported constructs.

## Test/Build Signals
- PRU tests that compile invalid TI-ABI constructs or invalid `-minrt` `main` signatures should produce target diagnostics.
- Pass-pipeline integration tests should verify the passes run only under their gating options.
