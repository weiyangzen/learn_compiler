# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/cntp_c8.c
## Purpose
This file is a GCC testsuite ACLE assembly test for AArch64 predicate population count intrinsics. It checks that the typed intrinsic spelling and, where present, the overloaded spelling lower to the expected instruction sequence recorded in the block comments. The cases emphasize don't-care/explicit predicate forms, predicate-number operand variants.
## Important APIs/Data Structures
- `TEST_COUNT_PN`: expands compact count-on-predicate test functions that return an integer count from a predicate-as-counter intrinsic.
- Test entry points/functions: `cntp_x0_pn0_2`, `cntp_x15_pn7_4`, `cntp_x17_pn8_2`, `cntp_x0_pn15_4`. These names encode operand shape, tie/untie status, predicate mode, lane index, or addressing variant.
- Expected instruction mnemonics observed in the checked assembly: `cntp`, `ret`.
## Control Flow
- DejaGnu directives at the top select whether the file must assemble directly for a feature-capable toolchain or only compile when that assembler feature is unavailable.
- Each `/** ... */` block declares the regex for the exact assembly body that `check-function-bodies` should find after compilation.
- The macro invocations expand tiny wrapper functions whose bodies are just intrinsic calls; code generation is therefore driven almost entirely by operand arrangement in the macro arguments.
## Dependencies
- `test_sve_acle.h` provides all `TEST_*` macro definitions, register naming conventions, and the `check-function-bodies` harness this file depends on.
- File-local target enablement is declared with `#pragma GCC target`: `+sve2p1`, `+sme2`.
- Feature gating from DejaGnu directives: `dg-do assemble` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns); `dg-do compile` on `aarch64_asm_sve2p1_ok` (AArch64 assembler support for SVE2.1 patterns).
## Integration Points
- These tests integrate with GCC's AArch64 ACLE lowering path: the intrinsic call in each wrapper must become the mnemonic shown in the corresponding comment block.
- They also integrate with the DejaGnu `check-function-bodies` scanner, so the file is part of the post-compilation assembly-shape validation layer rather than a runtime test.
## Risks
- The tests are brittle by design: harmless backend scheduling, register-allocation, or mnemonic-synonym changes can break the regex even when semantics stay correct.
- Conditional streaming-compatible pragmas mean SME/streaming support can legitimately alter assembly, so mismatched build flags are a practical source of false failures.
## Test/Build Signals
- Build gating: `assemble` requires `aarch64_asm_sve2p1_ok`; `compile` requires `aarch64_asm_sve2p1_ok`.
- Target-feature signals inside the source: `+sve2p1`, `+sme2`.
- Success signal: `dg-final { check-function-bodies ... }` must match the expected function-body regexes in the produced assembly output.
