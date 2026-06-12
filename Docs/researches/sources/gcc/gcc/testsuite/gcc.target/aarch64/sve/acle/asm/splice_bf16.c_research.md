# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/splice_bf16.c

## Purpose
This file checks splice code generation for `svbfloat16_t` via `svsplice_bf16` and the overloaded `svsplice` wrapper. It is focused on register tying behavior: direct in-place splice, second-operand tie cases that need temporary preservation, and untied cases that should use `movprfx` before `splice`.

## Important APIs/Data Structures
- Macro scaffolding: `TEST_UNIFORM_Z`. Each invocation pairs a typed ACLE intrinsic with its overloaded alias so the same codegen expectation covers both spellings.
- Intrinsics seen in this file: `svsplice_bf16`, `svsplice`.
- Type surface: SVE/vector types `svbfloat16_t`.
- Key assembly markers in the regex comments: `splice`, `mov`, `movprfx`.

## Control Flow
The three generated functions are the canonical tied-first, tied-second, and untied register-allocation cases, which is why the expected regex alternates between plain `splice` and `movprfx` plus `splice`. Covered function labels: `splice_bf16_tied1`, `splice_bf16_tied2`, `splice_bf16_untied`.

## Dependencies
- The file includes only `test_sve_acle.h`; all executable test bodies are macro-generated from that header rather than handwritten in this source.
- DejaGnu directives present here: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.

## Integration Points
- This source plugs into GCC's AArch64 SVE ACLE assembly tests, so its real integration point is the compiler pipeline from ACLE builtin expansion through final instruction selection.
- The paired typed and overloaded calls make this file a regression guard for both the front-end overload resolver and the backend matcher that emits the final AArch64 SVE opcode form.
- Register-tied cases explicitly probe how temporary copies and `movprfx` interact with later SVE instructions, which makes the file sensitive to register allocation and peephole changes.

## Risks
- The file is narrowly focused on register-shape lowering, so a compiler could still mishandle values semantically in cases that preserve the same visible `sel`/`splice` skeleton.
- Regexes tied to exact temporary-copy structure can require updates when equally-correct register allocation strategies appear.

## Test/Build Signals
- This source expands to 3 macro-generated test function(s), and every one is consumed by `check-function-bodies` rather than by a runtime harness.
- Build/test gating comes from the embedded DejaGnu directives: { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The regex comments are the strongest validation signal: if GCC emits a different opcode, predicate form, or address calculation than the one documented here, the testsuite match should fail.
