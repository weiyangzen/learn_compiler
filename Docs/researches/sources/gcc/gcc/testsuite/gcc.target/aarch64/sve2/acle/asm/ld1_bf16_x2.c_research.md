# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld1_bf16_x2.c
## Purpose
This file is a GCC testsuite ACLE assembly test for AArch64 predicated counted load intrinsics. It checks that the typed intrinsic spelling and, where present, the overloaded spelling lower to the expected instruction sequence recorded in the block comments. The cases emphasize merging predicate forms, zeroing predicate forms, don't-care/explicit predicate forms, vector-number addressing cases, predicate-number operand variants.
## Important APIs/Data Structures
- `TEST_LOAD_COUNT`: builds counted-load tests for tuple return types and addressing-mode variations.
- Test entry points/functions: `ld1_bf16_base`, `ld1_bf16_index`, `ld1_bf16_1`, `ld1_bf16_2`, `ld1_bf16_14`, `ld1_bf16_16` .... These names encode operand shape, tie/untie status, predicate mode, lane index, or addressing variant.
- Expected instruction mnemonics observed in the checked assembly: `ld1`, `ld1h`, `ret`, `incb`, `decb`, `addvl`, `mov`, `cntb`, `madd`, `mul`.
## Control Flow
- DejaGnu directives at the top select whether the file must assemble directly for a feature-capable toolchain or only compile when that assembler feature is unavailable.
- Each `/** ... */` block declares the regex for the exact assembly body that `check-function-bodies` should find after compilation.
- The macro invocations expand tiny wrapper functions whose bodies are just intrinsic calls; code generation is therefore driven almost entirely by operand arrangement in the macro arguments.
- Addressing tests walk immediate, register-offset, `addvl`/`incb`/`decb`, and vnum forms so the backend proves both direct encoding and fallback address synthesis.
## Dependencies
- `test_sve_acle.h` provides all `TEST_*` macro definitions, register naming conventions, and the `check-function-bodies` harness this file depends on.
- File-local target enablement is declared with `#pragma GCC target`: `+sve2p1`, `+sme2`.
- Feature gating from DejaGnu directives: `dg-do assemble` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns); `dg-do compile` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns).
## Integration Points
- These tests integrate with GCC's AArch64 ACLE lowering path: the intrinsic call in each wrapper must become the mnemonic shown in the corresponding comment block.
- They also integrate with the DejaGnu `check-function-bodies` scanner, so the file is part of the post-compilation assembly-shape validation layer rather than a runtime test.
- Where both typed and overloaded ACLE forms are present, the file checks that both front-end spellings converge on the same backend pattern, which guards the overloaded intrinsic resolution logic as well as instruction selection.
- The tuple-load cases additionally touch ABI-facing tuple return handling, predicate-number register selection, and address formation for scalable vector-length units.
## Risks
- The tests are brittle by design: harmless backend scheduling, register-allocation, or mnemonic-synonym changes can break the regex even when semantics stay correct.
- The load-addressing cases are sensitive to assembler encoding limits, tuple register constraints, ILP32 exclusions, and predicate register remapping, making them a common place for target-specific fallout.
- Conditional streaming-compatible pragmas mean SME/streaming support can legitimately alter assembly, so mismatched build flags are a practical source of false failures.
## Test/Build Signals
- Build gating: `assemble` requires `aarch64_asm_sve2p1_ok`; `compile` requires `aarch64_asm_sve2p1_ok`.
- Target-feature signals inside the source: `+sve2p1`, `+sme2`.
- Success signal: `dg-final { check-function-bodies ... }` must match the expected function-body regexes in the produced assembly output.
- The file contains an explicit non-`ilp32` condition in the final body check, so 32-bit ABI configurations are a known special case.
