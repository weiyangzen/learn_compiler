# Research: sources/gcc/gcc/testsuite/gcc.target/i386/eh_return-1.c

## Purpose
This is a compile-only x86 code-generation regression test. Its main purpose is to pin down emitted instructions, function-body shape, or other backend-visible output for the specific construct in `eh_return-1.c`.

## Important APIs/Data Structures
- Functions defined: `_Unwind_RaiseException`
- Builtins/intrinsics touched: `__builtin_memcpy`, `__builtin_frob_return_addr`, `__builtin_eh_return`
- Key data structures: arrays `array[48]`; structs `_Unwind_Context`

## Control Flow
The file centers on a single function body, `_Unwind_RaiseException`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -mincoming-stack-boundary=4 -march=haswell -mno-avx512f -mtune-ctrl=avx256_move_by_pieces`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times`, `scan-assembler-not` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_memcpy`, `__builtin_frob_return_addr`, `__builtin_eh_return`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mincoming-stack-boundary=4 -march=haswell -mno-avx512f -mtune-ctrl=avx256_move_by_pieces`
- Final checks: `/* { dg-final { scan-assembler-times "vmovdqu\[ \\t\]+\[^\n\]*%ymm" 4 } } */`; `/* { dg-final { scan-assembler-not "and\[^\n\r]*%\[re\]sp" } } */`
