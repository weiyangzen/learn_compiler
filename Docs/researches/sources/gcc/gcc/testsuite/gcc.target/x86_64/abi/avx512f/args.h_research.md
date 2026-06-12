# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512f/args.h

## Purpose
This header is the ABI support contract for the `AVX512F` x86_64 calling-convention tests. It names the argument registers, defines register-snapshot storage types, and provides macros that let the nearby tests compare expected argument placement against the register image captured by assembly helpers.

## Important APIs/Data Structures
Important definitions include the integer register aliases `rdi, rsi, rdx, rcx, r8, r9`, the floating/vector argument aliases `zmm0, zmm1, zmm2, zmm3, zmm4, zmm5, zmm6, zmm7`, helper wrappers `WRAP_CALL` and `WRAP_RET`, and snapshot storage types `ZMM_T`, `X87_T` plus `IntegerRegisters`, `FloatRegisters`. Macros such as `clear_struct_registers`, `clear_int_registers`, `check_int_arguments`, and the vector-specific `check_*_arguments` are the main test-facing API.

## Control Flow
The header itself has no runtime control flow, but its macros define the lifecycle used by the tests: clear the captured state, preload expected register images into `fregs`/`iregs`, redirect a call through `snapshot` or `snapshot_ret`, then assert that the saved global register arrays match expectations. Variants with wider vectors simply scale that same protocol to XMM, YMM, or ZMM-sized payloads.

## Dependencies
The header depends on <immintrin.h>, <string.h> and on external globals/functions supplied by the matching `asm-support` file (`callthis`, `snapshot`, `snapshot_ret`, register arrays, and `volatile_var`). The vector variants depend on the corresponding intrinsic types being available through the configured compiler flags.

## Integration Points
All nearby `test_*` sources include this header to share one register model, and the assembly support file implements the exact globals and entry points named here. The header therefore sits at the center of each ABI sub-suite: if its register aliases or storage unions are wrong, every passing/returning/varargs test built on top of it becomes misleading.

## Risks
Several macros carry `TODO` comments or hard-code assumptions about the SysV AMD64 register set and about how many floating/vector argument registers are relevant. Because the checks compare raw memory images and stack addresses, they are sensitive to ABI changes, compiler canonicalization of vector types, and platform differences such as Darwin symbol naming handled elsewhere.

## Test/Build Signals
This is a header-only support file, so its 'build signal' is successful inclusion by the runtime ABI tests. The clearest internal signals are the presence of the wrapper macros, the register alias tables, and the check/clear macros that every subtest relies on.
