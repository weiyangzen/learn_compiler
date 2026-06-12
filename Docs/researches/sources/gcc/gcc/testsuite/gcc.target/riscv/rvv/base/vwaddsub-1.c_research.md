# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vwaddsub-1.c

## Purpose
Checks widening add/subtract scalar masked intrinsics with exact body matching, including a degenerate case that should collapse to `vadd.vx` rather than a widening op when the scalar comes from an 8-bit external object.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vwadd_wx_i64m8_m, __riscv_vwsub_wx_i64m8_m, __riscv_vwadd_wx_i32m8_m

## Control Flow
Three direct wrappers call widening add/sub intrinsics under masks. The first two require exact `vwadd.wx`/`vwsub.wx` bodies, while the third intentionally uses an 8-bit external scalar so combine and sign/zero-extension rules can reduce the pattern to a plain masked `vadd.vx`.

## Dependencies
- Headers: stdint.h, riscv_vector.h
- DejaGnu mode: compile { target { { ! riscv_abi_e } && rv64 } } }
- Additional test harness options: riscv_v; -std=gnu99 -O3 -fno-schedule-insns -fno-schedule-insns2 -Wno-pedantic

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- Integrates with the GCC testsuite DejaGnu harness through `check-function-bodies` or `scan-assembler*` directives, so success depends on stable code generation rather than runtime output.
- Observes the RVV configuration path (`vsetvli`/`vsetivli` or `vsetvl` builtins), which is where extension restrictions and AVL choices surface.

## Risks
- The test is code-shape oriented, so backend pattern renaming, instruction selection drift, or front-end builtin rule changes are the main failure modes.

## Test/Build Signals
Compile mode: compile { target { { ! riscv_abi_e } && rv64 } } }. Extra options: riscv_v; -std=gnu99 -O3 -fno-schedule-insns -fno-schedule-insns2 -Wno-pedantic. Uses `check-function-bodies` to regex-match entire function bodies. Assembler/body signals: check-function-bodies "**" "".
