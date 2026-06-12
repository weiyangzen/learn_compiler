# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/crc-12-zbkc.c

## Purpose
Executes a runtime regression test that validates the generated code through `main` and abort-based checks instead of relying only on assembly pattern matching.

## Important APIs/Data Structures
- Headers consumed: `../../gcc.dg/torture/crc-12.c`. These headers expose target-specific intrinsic declarations or standard types used by the test.

## Control Flow
The file contains no executable control-flow body; it is driven entirely by preprocessor checks, directives, or declarative test metadata.

## Dependencies
- Header dependencies: `../../gcc.dg/torture/crc-12.c`.
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } }`.
- Compiler options under test: `{ dg-options "-march=rv64gc_zbkc -fdump-tree-crc -fdump-rtl-dfinish  -fdisable-tree-phiopt2 -fdisable-tree-phiopt3" { target { rv64 } } }`; `{ dg-options "-march=rv32gc_zbkc -fdump-tree-crc -fdump-rtl-dfinish  -fdisable-tree-phiopt2 -fdisable-tree-phiopt3" { target { rv32 } } }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Its main compiler-facing integration is through target headers such as `../../gcc.dg/torture/crc-12.c`. Success is consumed by follow-on harness checks including `{ dg-final { scan-tree-dump "calculates CRC!" "crc"} }`, `{ dg-final { scan-tree-dump-times "Couldn't generate faster CRC code." 0 "crc"} }`, `{ dg-final { scan-rtl-dump "clmul" "dfinish"} }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.
- Runtime variants rely on deterministic evaluation and `__builtin_abort`; if undefined behavior or environment-sensitive assumptions sneak in, failures become harder to diagnose than pure assembly-scan tests.

## Test/Build Signals
- Action: `{ dg-do run { target riscv_zbkc_ok } }`.
- Options: `{ dg-options "-march=rv64gc_zbkc -fdump-tree-crc -fdump-rtl-dfinish  -fdisable-tree-phiopt2 -fdisable-tree-phiopt3" { target { rv64 } } }`; `{ dg-options "-march=rv32gc_zbkc -fdump-tree-crc -fdump-rtl-dfinish  -fdisable-tree-phiopt2 -fdisable-tree-phiopt3" { target { rv32 } } }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-O0" "-O1" "-Og" } }`.
- Final verification: `{ dg-final { scan-tree-dump "calculates CRC!" "crc"} }`; `{ dg-final { scan-tree-dump-times "Couldn't generate faster CRC code." 0 "crc"} }`; `{ dg-final { scan-rtl-dump "clmul" "dfinish"} }`.
