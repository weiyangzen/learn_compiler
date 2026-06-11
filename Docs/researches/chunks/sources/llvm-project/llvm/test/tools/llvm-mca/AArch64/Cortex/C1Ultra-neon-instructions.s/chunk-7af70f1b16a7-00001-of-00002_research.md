## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s`

This is a generated LLVM lit/FileCheck test for `llvm-mca` instruction-table output on AArch64 `-mcpu=c1-ultra`. It validates scheduling-model data for a broad NEON/AArch64 SIMD instruction corpus by running:

```sh
llvm-mca -mtriple=aarch64 -mcpu=c1-ultra -mattr=+aes -instruction-tables < %p/../Inputs/neon-instructions.s
```

Purpose: ensure the C1 Ultra machine model reports expected uop counts, latencies, reciprocal throughput, load/store flags, side-effect flags, resource names, aggregate pressure, and per-instruction pressure for NEON instructions. The visible checks cover integer/vector arithmetic, logical ops, compares, AES, floating-point arithmetic/conversions, reciprocal/sqrt estimates, vector loads/stores, table lookups, shifts, saturating/narrowing ops, dot products, and element moves.

Important visible configuration/symbols:
- `# RUN:` is the lit test command.
- `%p/../Inputs/neon-instructions.s` is the shared assembly input being analyzed.
- `-mtriple=aarch64`, `-mcpu=c1-ultra`, and `-mattr=+aes` select the target, CPU scheduling model, and AES feature availability.
- `FileCheck %s` compares `llvm-mca` output against this file’s `# CHECK` directives.
- Resource names checked include `C1UUnitB`, `C1UUnitCME`, `C1UUnitD`, `C1UUnitFlg`, `C1UUnitL23`, `C1UUnitLS0`, `C1UUnitLS1`, `C1UUnitM0`, `C1UUnitM1`, `C1UUnitS0`-`S5`, and `C1UUnitV0`-`V5`.

Dependencies and integration role:
- Depends on LLVM test infrastructure: `llvm-mca`, `FileCheck`, and lit substitution `%p`.
- Depends on the external visible-by-reference input file `../Inputs/neon-instructions.s`; the checked instruction order mirrors that input.
- Integrates with LLVM’s AArch64 scheduling-model tests, specifically guarding C1 Ultra instruction scheduling metadata used by `llvm-mca`.
- The `update_mca_test_checks.py` note indicates the assertions are generated, so manual edits should usually be made by changing the model/input and regenerating checks.

Risks:
- Very brittle by design: any scheduling model change, formatting change in `llvm-mca`, instruction alias printing change, or input ordering change can invalidate many lines.
- Because the visible chunk includes only part of the file, the resource-pressure-by-instruction table is incomplete here; conclusions about the full test coverage should be limited to the visible instructions.
- The shared input dependency means failures may come from changes outside this file.
- Some rows mark `MayLoad`, `MayStore`, or side effects (`U`), so regressions can be semantic flags as well as timing/resource changes.

Study notes:
- Most simple vector ALU ops are checked as `1` uop, latency `2`, throughput around `0.17`, using the six visible vector units.
- Cross-domain scalar-to-vector `dup` from GPRs shows different pressure, notably on `C1UUnitM0` in the visible resource table.
- Loads use `C1UUnitL23` plus `LS0/LS1`; post-indexed forms add small integer/side resource pressure.
- Stores show `MayStore` and larger throughput for wider multi-register stores.
- Expensive FP ops stand out: visible `fdiv`/`fsqrt` have much higher latency and throughput than ordinary FP arithmetic.
- AES and polynomial multiply instructions are included because the run enables `+aes`.
