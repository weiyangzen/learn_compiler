# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vqaddq_n_u32.c

## Purpose
This GCC ARM MVE testsuite case exercises `vqaddq_n_u32` as an immediate or scalar-operand form through `arm_mve.h`. It is structured to prove that the intrinsic call pattern lowers under `arm_v8_1m_mve_ok` with `-O2` into the expected MVE instruction sequence captured by the embedded assembler regex. The paired `foo`/`foo1` entry points cross-check the fully typed intrinsic against the overloaded shorthand so both API surfaces map to the same backend expansion.

## Important APIs/Data Structures
The file depends on `#include "arm_mve.h"` and uses the following key interfaces: `vqaddq_n_u32`, `vqaddq`. Important vector or predicate data types visible in the source are `uint32x4_t`.
Wrapper signatures: `foo` returns `uint32x4_t` from parameter list `(uint32x4_t a, uint32_t b)`; `foo1` returns `uint32x4_t` from parameter list `(uint32x4_t a, uint32_t b)`; `foo2` returns `uint32x4_t` from parameter list `(uint32x4_t a)`

## Control Flow
Control flow is intentionally minimal: each wrapper is straight-line code whose only job is to feed a specific operand shape into the intrinsic and return the result. `foo` uses the explicit typed spelling while `foo1` repeats the same operation with the overloaded alias, so the test compares two frontend routes into one lowering path.

## Dependencies
Source-level dependencies are limited to the listed file content plus the GCC testsuite directive comments at the top of the file. `dg-require-effective-target arm_v8_1m_mve_ok` gates execution to toolchains that advertise the required MVE capability, `dg-add-options arm_v8_1m_mve` injects the matching architecture flags, and `dg-additional-options "-O2"` fixes the optimization context used for code generation. `check-function-bodies` adds a regex-based assembler contract embedded directly in the comment blocks above each wrapper.

## Integration Points
The integration point is GCC's ARM MVE intrinsic lowering pipeline: the frontend parses the intrinsic from `arm_mve.h`, the middle end preserves the operand form under optimization, and the backend must select the mnemonic pattern summarized as `vqadd.u32	q[0-9]+, q[0-9]+, (?:ip|fp|r[0-9]+)(?:	@.*|)`. The test also integrates with the DejaGnu harness through its `dg-final` checks, which make assembler text part of the pass/fail contract.

## Risks
The main risk is brittleness around assembler-pattern matching rather than semantic execution. A backend change that preserves behavior but renames registers, reshapes scheduling, or slightly changes emitted syntax can break the regex contract. Because both wrappers usually compile to the same body shape, the test is stronger on API coverage than on distinguishing two independent implementations. Immediate-form cases only exercise the literal encoded in the source, so they do not prove acceptance or rejection boundaries for other immediates.

## Test/Build Signals
Build and test signals are entirely static and codegen-oriented. The file requires `arm_v8_1m_mve_ok`, adds `arm_v8_1m_mve`, and compiles with `-O2`. Success means the checked function bodies match the embedded regexes for the expected instruction sequence. The final negative check forbids `__ARM_undef`, catching fallback expansion to undefined helpers or unsupported intrinsic stubs.
