# Research: sources/gcc/gcc/config/riscv/riscv-d.cc

## Purpose
This file implements the D frontend hooks for the RISC-V target. It exposes target-version strings and target-info handlers so D source can query ABI-related properties of the current RISC-V compilation target.

## Important APIs/Data Structures
- `riscv_d_target_versions()`: emits D builtin version identifiers based on XLEN and floating-point mode.
- `riscv_d_handle_target_float_abi()`: translates `riscv_abi` into `"soft"`, `"single"`, or `"double"` for `__traits(getTargetInfo, "floatAbi")`.
- `riscv_d_register_target_info()`: registers a handler table of `d_target_info_spec` entries with the D frontend.

## Control Flow
`riscv_d_target_versions` checks `TARGET_64BIT` to emit either `RISCV64` or `RISCV32`, then checks `TARGET_HARD_FLOAT` to emit either `D_HardFloat` or `D_SoftFloat`. `riscv_d_handle_target_float_abi` switches over `riscv_abi`, collapsing the integer ABIs to `"soft"`, the `F` ABIs to `"single"`, and the `D` ABIs to `"double"`, before returning a string literal tree node. `riscv_d_register_target_info` builds a small static handler array and passes it to the frontend.

## Dependencies
The file depends on D frontend headers `d/d-target.h` and `d/d-target-def.h`, generic target state from `target.h` and `tm_d.h`, and the global `riscv_abi` enum values from the target option layer.

## Integration Points
- Implements the hooks named by `riscv-d.h`.
- Feeds D frontend version-selection logic.
- Supplies the D frontend’s target-info query mechanism for `floatAbi`.

## Risks
The file mirrors ABI classification logic from the target option space into D frontend strings. If new ABIs are added and this switch is not updated, D code can get empty or stale `floatAbi` answers. The split between `TARGET_HARD_FLOAT` and ABI string reporting also assumes those concepts remain aligned.

## Test/Build Signals
There are no local selftests. Regressions would show up in D target-version detection and `__traits(getTargetInfo)` results. Build failures would likely be limited to hook signature or enum drift.
