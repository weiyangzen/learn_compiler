# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/hsubr_u16.c
## Purpose
This file is a GCC testsuite ACLE assembly test for AArch64 reversed halving subtract intrinsics. It checks that the typed intrinsic spelling and, where present, the overloaded spelling lower to the expected instruction sequence recorded in the block comments. The cases emphasize tied operand/output cases, untied register-allocation cases, merging predicate forms, zeroing predicate forms, don't-care/explicit predicate forms, scalar register and immediate operand forms.
## Important APIs/Data Structures
- `TEST_UNIFORM_Z`: builds uniform vector-result test functions for vector-only operands.
- `TEST_UNIFORM_ZX`: builds uniform vector-result test functions that also cover scalar immediate or scalar-register operands.
- Test entry points/functions: `hsubr_u16_m_tied1`, `hsubr_u16_m_tied2`, `hsubr_u16_m_untied`, `hsubr_w0_u16_m_tied1`, `hsubr_w0_u16_m_untied`, `hsubr_11_u16_m_tied1` .... These names encode operand shape, tie/untie status, predicate mode, lane index, or addressing variant.
- Expected instruction mnemonics observed in the checked assembly: `hsubr`, `uhsubr`, `ret`, `mov`, `movprfx`, `uhsub`.
## Control Flow
- DejaGnu directives at the top select whether the file must assemble directly for a feature-capable toolchain or only compile when that assembler feature is unavailable.
- Each `/** ... */` block declares the regex for the exact assembly body that `check-function-bodies` should find after compilation.
- The macro invocations expand tiny wrapper functions whose bodies are just intrinsic calls; code generation is therefore driven almost entirely by operand arrangement in the macro arguments.
- `tied*` cases verify that existing destination/source aliasing is preserved without unnecessary moves, while `untied` cases usually expect `movprfx`, `mov`, or equivalent copy setup.
- Files with `_m`, `_z`, and `_x` variants check how predicate semantics affect prologue copies such as `movprfx ... p0/z` versus straight predicated execution.
## Dependencies
- `test_sve_acle.h` provides all `TEST_*` macro definitions, register naming conventions, and the `check-function-bodies` harness this file depends on.
## Integration Points
- These tests integrate with GCC's AArch64 ACLE lowering path: the intrinsic call in each wrapper must become the mnemonic shown in the corresponding comment block.
- They also integrate with the DejaGnu `check-function-bodies` scanner, so the file is part of the post-compilation assembly-shape validation layer rather than a runtime test.
## Risks
- The tests are brittle by design: harmless backend scheduling, register-allocation, or mnemonic-synonym changes can break the regex even when semantics stay correct.
- Existing `xfail` annotations document known code-generation instability; removing them without fixing the backend could create spurious regressions.
## Test/Build Signals
- Build gating is implicit; the file still relies on the surrounding AArch64 SVE/ACLE testsuite environment plus any local `#pragma GCC target` options.
- Success signal: `dg-final { check-function-bodies ... }` must match the expected function-body regexes in the produced assembly output.
