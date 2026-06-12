# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/memtag_1.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__arm_mte_create_random_tag, __arm_mte_exclude_tag, __arm_mte_increment_tag, __arm_mte_ptrdiff, __arm_mte_get_tag, ...`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_mte_create_random_tag`, `__arm_mte_exclude_tag`, `__arm_mte_increment_tag`, `__arm_mte_ptrdiff`, `__arm_mte_get_tag`, `__arm_mte_set_tag`. Top-level wrappers/helpers: `test_memtag_1(void *p)`, `test_memtag_2(void *p)`, `test_memtag_3(void *p)`, `test_memtag_4(void *p, void *q)`, `test_memtag_5(void *p)`, `test_memtag_6(void *p)`.

## Control Flow
Execution is case-by-case through `test_memtag_1`, `test_memtag_2`, `test_memtag_3`, `test_memtag_4`, `test_memtag_5` and related wrappers; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-require-effective-target lp64 }`; `{ dg-options "-O3 -march=armv8.5-a+memtag" }`; `{ dg-final { scan-assembler-times {irg\tx..?, x..?\n} 1 } }`; `{ dg-final { scan-assembler-times {gmi\tx..?, x..?, x..?\n} 1 } }`; `{ dg-final { scan-assembler-times {subp\tx..?, x..?, x..?\n} 1 } }`; `{ dg-final { scan-assembler-times {addg\tx..?, x..?, #0, #1\n} 1 } }`; `{ dg-final { scan-assembler-times {ldg\tx..?, \[x..?, #0\]\n} 1 } }`; `{ dg-final { scan-assembler-times {stg\tx..?, \[x..?\]\n} 1 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
