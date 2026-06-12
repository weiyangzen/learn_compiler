# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/dup_laneq_bf16.c
## Purpose
This file is a GCC testsuite ACLE assembly test for AArch64 lane broadcast from a fixed lane within a quad slice intrinsics. It checks that the typed intrinsic spelling and, where present, the overloaded spelling lower to the expected instruction sequence recorded in the block comments. The cases emphasize tied operand/output cases, untied register-allocation cases, lane-immediate selection cases, scalar register and immediate operand forms.
## Important APIs/Data Structures
- `TEST_UNIFORM_Z`: builds uniform vector-result test functions for vector-only operands.
- Test entry points/functions: `dup_laneq_0_bf16_tied1`, `dup_laneq_0_bf16_untied`, `dup_laneq_3_bf16`, `dup_laneq_4_bf16`, `dup_laneq_7_bf16`. These names encode operand shape, tie/untie status, predicate mode, lane index, or addressing variant.
- Expected instruction mnemonics observed in the checked assembly: `dup`, `dupq`, `ret`.
## Control Flow
- DejaGnu directives at the top select whether the file must assemble directly for a feature-capable toolchain or only compile when that assembler feature is unavailable.
- Each `/** ... */` block declares the regex for the exact assembly body that `check-function-bodies` should find after compilation.
- The macro invocations expand tiny wrapper functions whose bodies are just intrinsic calls; code generation is therefore driven almost entirely by operand arrangement in the macro arguments.
- `tied*` cases verify that existing destination/source aliasing is preserved without unnecessary moves, while `untied` cases usually expect `movprfx`, `mov`, or equivalent copy setup.
## Dependencies
- `test_sve_acle.h` provides all `TEST_*` macro definitions, register naming conventions, and the `check-function-bodies` harness this file depends on.
- File-local target enablement is declared with `#pragma GCC target`: `+sve2p1`.
- Feature gating from DejaGnu directives: `dg-do assemble` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns); `dg-do compile` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns).
- `dg-skip-if` excludes some streaming-compatible builds, which means the test intentionally avoids environments where the expected encoding or macro expansion is different.
## Integration Points
- These tests integrate with GCC's AArch64 ACLE lowering path: the intrinsic call in each wrapper must become the mnemonic shown in the corresponding comment block.
- They also integrate with the DejaGnu `check-function-bodies` scanner, so the file is part of the post-compilation assembly-shape validation layer rather than a runtime test.
- Where both typed and overloaded ACLE forms are present, the file checks that both front-end spellings converge on the same backend pattern, which guards the overloaded intrinsic resolution logic as well as instruction selection.
## Risks
- The tests are brittle by design: harmless backend scheduling, register-allocation, or mnemonic-synonym changes can break the regex even when semantics stay correct.
- Conditional streaming-compatible pragmas mean SME/streaming support can legitimately alter assembly, so mismatched build flags are a practical source of false failures.
## Test/Build Signals
- Build gating: `assemble` requires `aarch64_asm_sve2p1_ok`; `compile` requires `aarch64_asm_sve2p1_ok`.
- Target-feature signals inside the source: `+sve2p1`.
- `dg-skip-if` indicates this source is not expected to produce stable results for at least one streaming-compatible configuration.
- Success signal: `dg-final { check-function-bodies ... }` must match the expected function-body regexes in the produced assembly output.
