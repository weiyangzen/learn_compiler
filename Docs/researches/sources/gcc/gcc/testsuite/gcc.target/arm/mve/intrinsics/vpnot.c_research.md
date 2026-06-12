# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/vpnot.c

## Purpose
This GCC ARM MVE testsuite case exercises `vpnot` as the base vector form through `arm_mve.h`. It is structured to prove that the intrinsic call pattern lowers under `arm_v8_1m_mve_ok` with `-O2` into the expected MVE instruction sequence captured by the embedded assembler regex.

## Important APIs/Data Structures
The file depends on `#include "arm_mve.h"` and uses the following key interfaces: `vpnot`, `vmrs`. Important vector or predicate data types visible in the source are `mve_pred16_t`.
Wrapper signatures: `foo` returns `mve_pred16_t` from parameter list `(mve_pred16_t a)`

## Control Flow
Control flow is intentionally minimal: each wrapper is straight-line code whose only job is to feed a specific operand shape into the intrinsic and return the result. Predicated variants pass a `mve_pred16_t` value that the expected assembly comments show being transferred into `p0` via `vmsr`, followed by `vpst` and the predicated data-processing instruction.

## Dependencies
Source-level dependencies are limited to the listed file content plus the GCC testsuite directive comments at the top of the file. `dg-require-effective-target arm_v8_1m_mve_ok` gates execution to toolchains that advertise the required MVE capability, `dg-add-options arm_v8_1m_mve` injects the matching architecture flags, and `dg-additional-options "-O2"` fixes the optimization context used for code generation. `check-function-bodies` adds a regex-based assembler contract embedded directly in the comment blocks above each wrapper.

## Integration Points
The integration point is GCC's ARM MVE intrinsic lowering pipeline: the frontend parses the intrinsic from `arm_mve.h`, the middle end preserves the operand form under optimization, and the backend must select the mnemonic pattern summarized as `vmsr	p0, (?:ip|fp|r[0-9]+)(?:	@.*|); vpnot(?:	@.*|); vmrs	(?:ip|fp|r[0-9]+), p0(?:	@.*|)`. The test also integrates with the DejaGnu harness through its `dg-final` checks, which make assembler text part of the pass/fail contract.

## Risks
The main risk is brittleness around assembler-pattern matching rather than semantic execution. A backend change that preserves behavior but renames registers, reshapes scheduling, or slightly changes emitted syntax can break the regex contract. Predicated cases also assume the `p0` setup and `vpst` sequence remains visible after optimization, which can make them sensitive to backend restructuring.

## Test/Build Signals
Build and test signals are entirely static and codegen-oriented. The file requires `arm_v8_1m_mve_ok`, adds `arm_v8_1m_mve`, and compiles with `-O2`. Success means the checked function bodies match the embedded regexes for the expected instruction sequence. The final negative check forbids `__ARM_undef`, catching fallback expansion to undefined helpers or unsupported intrinsic stubs.
