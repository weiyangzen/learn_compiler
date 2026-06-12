# Research: sources/gcc/gcc/testsuite/gcc.dg/crc-not-crc-1.c

## Purpose
This file is a GCC `gcc.dg` testcase for guarding CRC recognition so ordinary loops are not misidentified as CRC idioms. The primary harness mode is `compile`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The executable surface is concentrated in not_crcu8. DejaGnu metadata narrows the contract with dg-do: compile, dg-options: -fdump-tree-crc -O2, dg-final: { scan-tree-dump-times "crcu8 function maybe contains CRC calculation" 0 "crc.

## Important APIs/Data Structures
- Function definitions under test: not_crcu8.
- Typedef names that carry layout or debug-info expectations: ee_u16, ee_u8.
- File-scope objects or sentinels: x16, carry.

## Control Flow
Control reaches the interesting behavior through not_crcu8. Visible control constructs include 2 `if` occurrences, 1 `for`, 1 `return`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: compile, dg-options: -fdump-tree-crc -O2, dg-final: { scan-tree-dump-times "crcu8 function maybe contains CRC calculation" 0 "crc.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/crc-not-crc-1.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Pattern-recognition tests can fail either from missed optimization opportunities or from over-aggressive recognition that rewrites non-target idioms.

## Test/Build Signals
Build/test signal summary: 27 source lines, 687 bytes, 3 directive categories, harness mode `compile`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle.
