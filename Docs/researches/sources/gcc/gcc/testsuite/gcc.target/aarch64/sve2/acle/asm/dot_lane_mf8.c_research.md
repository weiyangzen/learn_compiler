# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/dot_lane_mf8.c
## Purpose
This file is a GCC testsuite ACLE assembly test for AArch64 dot lane intrinsics. It checks that the typed intrinsic spelling and, where present, the overloaded spelling lower to the expected instruction sequence recorded in the block comments. The cases emphasize tied operand/output cases, untied register-allocation cases, zeroing predicate forms, lane-immediate selection cases, scalar register and immediate operand forms.
## Important APIs/Data Structures
- `TEST_DUAL_LANE_REG`: builds lane-indexed tests that force specific source lane registers and exercise save/restore or move handling.
- `TEST_DUAL_Z`: emits paired intrinsic wrappers that compare typed and overloaded vector forms for the same destination register pattern.
- `TEST_DUAL_Z_REV`: emits paired intrinsic wrappers with reversed operand pressure to exercise register allocation and tied-source/output cases.
- Test entry points/functions: `dot_lane_0_f16_tied1`, `dot_lane_0_f16_tied2`, `dot_lane_0_f16_tied3`, `dot_lane_0_f16_untied`, `dot_lane_1_f16`, `dot_lane_z8_f16` .... These names encode operand shape, tie/untie status, predicate mode, lane index, or addressing variant.
- Expected instruction mnemonics observed in the checked assembly: `dot`, `msr fpmr`, `fdot`, `ret`, `mov`, `movprfx`, `ldr`.
- FP8-oriented files also exercise the `fpmr` control path via `msr fpmr, <xN>` before the data instruction, so the tests cover both the arithmetic/conversion opcode and FPM state setup.
## Control Flow
- DejaGnu directives at the top select whether the file must assemble directly for a feature-capable toolchain or only compile when that assembler feature is unavailable.
- Each `/** ... */` block declares the regex for the exact assembly body that `check-function-bodies` should find after compilation.
- The macro invocations expand tiny wrapper functions whose bodies are just intrinsic calls; code generation is therefore driven almost entirely by operand arrangement in the macro arguments.
- `tied*` cases verify that existing destination/source aliasing is preserved without unnecessary moves, while `untied` cases usually expect `movprfx`, `mov`, or equivalent copy setup.
## Dependencies
- `test_sve_acle.h` provides all `TEST_*` macro definitions, register naming conventions, and the `check-function-bodies` harness this file depends on.
- File-local target enablement is declared with `#pragma GCC target`: `+fp8dot2+fp8dot4`, `+ssve-fp8dot2+ssve-fp8dot4`.
- Feature gating from DejaGnu directives: `dg-do assemble` on `aarch64_asm_fp8dot2_ok` (AArch64 assembler support for FP8 dot-product instructions); `dg-do compile` on `aarch64_asm_fp8dot2_ok` (AArch64 assembler support for FP8 dot-product instructions).
## Integration Points
- These tests integrate with GCC's AArch64 ACLE lowering path: the intrinsic call in each wrapper must become the mnemonic shown in the corresponding comment block.
- They also integrate with the DejaGnu `check-function-bodies` scanner, so the file is part of the post-compilation assembly-shape validation layer rather than a runtime test.
- FP8 conversion and dot/matrix files bridge ACLE builtins with architectural control-state handling through `fpmr`, so they cover more than a pure arithmetic opcode mapping.
## Risks
- The tests are brittle by design: harmless backend scheduling, register-allocation, or mnemonic-synonym changes can break the regex even when semantics stay correct.
- FP8/FPMR files depend on both instruction availability and control-register sequencing; missing target features or altered `fpmr` setup ordering will cause failures.
- Conditional streaming-compatible pragmas mean SME/streaming support can legitimately alter assembly, so mismatched build flags are a practical source of false failures.
## Test/Build Signals
- Build gating: `assemble` requires `aarch64_asm_fp8dot2_ok`; `compile` requires `aarch64_asm_fp8dot2_ok`.
- Target-feature signals inside the source: `+fp8dot2+fp8dot4`, `+ssve-fp8dot2+ssve-fp8dot4`.
- Success signal: `dg-final { check-function-bodies ... }` must match the expected function-body regexes in the produced assembly output.
