# Research: sources/gcc/gcc/config/mips/rtems.h

## Purpose
This header applies RTEMS-specific MIPS defaults. It injects RTEMS preprocessor builtins and disables small-data use by forcing `-G0`.

## Important APIs/data structures
- `TARGET_OS_CPP_BUILTINS()`: defines `__rtems__`, `__USE_INIT_FINI__`, and asserts `system=rtems`.
- `MIPS_DEFAULT_GVALUE 0`: disables `.sdata` by default because RTEMS BSPs expect `-G0`.

## Control flow
At compile time:
1. The OS builtin hook emits RTEMS-specific preprocessor symbols.
2. The small-data threshold default is overridden to zero, preventing implicit placement in `.sdata` unless the user explicitly changes behavior elsewhere.

## Dependencies
- Depends on generic MIPS target hooks consuming `TARGET_OS_CPP_BUILTINS` and `MIPS_DEFAULT_GVALUE`.
- Assumes RTEMS BSPs are built around the no-small-data convention.

## Integration points
- Preprocessor integration for RTEMS-aware source code.
- Code generation and linker integration through the disabled small-data default.
- Runtime integration via `__USE_INIT_FINI__`, which affects init/fini handling expectations in system code.

## Risks
- Changing `MIPS_DEFAULT_GVALUE` would break BSP assumptions about section layout and runtime support.
- The header is intentionally minimal; adding generic Unix-like assumptions here would be a target mismatch.

## Test/build signals
- Preprocessing should expose `__rtems__` and `__USE_INIT_FINI__`.
- Assembly/object inspection should show no implicit `.sdata` placement under default options.
- BSP and link tests are the practical validation for the forced `-G0` policy.
