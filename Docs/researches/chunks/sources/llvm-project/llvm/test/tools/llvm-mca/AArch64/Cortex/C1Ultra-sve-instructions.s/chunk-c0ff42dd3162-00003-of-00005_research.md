## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-sve-instructions.s`

This chunk is a FileCheck expectation block for an `llvm-mca` AArch64 Cortex C1Ultra SVE instruction test. It verifies per-instruction resource-pressure output: each `# CHECK-NEXT:` line expects a row of numeric resource usage followed by the exact SVE instruction spelling.

Important visible mechanisms:

- `CHECK-NEXT` enforces strict ordering and exact formatted output, so this is a regression test for both scheduling data and printed instruction normalization.
- The covered instruction families are mainly SVE loads/prefetches, predicate operations, moves, shifts, integer arithmetic, reductions, and crypto-related ops.
- Memory coverage includes `ld1*`, replicated loads `ld1r*`, first-faulting `ldff1*`, non-faulting `ldnf1*`, non-temporal `ldnt1*`, `ldr` for `p`/`z` registers, and `prfb`/`prfd`/`prfh`/`prfw`.
- Predicate and mask operations include `ptrue`, `ptrues`, `pfalse`, `pfirst`, `pnext`, `ptest`, `punpk*`, `rdffr`, `setffr`, `match`, `nmatch`, `nand`, `nor`, `not`, `orr`, and flag-setting variants.
- Vector ALU coverage includes `lsl`, `lsr`, `lslr`, `lsrr`, `mov`, `movprfx`, `mad`, `mla`, `mls`, `msb`, `mul`, `pmul`, `pmull*`, `neg`, `orr`, `smax*`, `sadd*`, `sabd*`, `shadd`, `shsub`, narrowing shifts, reversals, `scvtf`, and `sdiv`.
- System/SVE control register forms are also checked via `mrs x3, ID_AA64ZFR0_EL1`, `mrs x3, ZCR_EL*`, and `msr ZCR_EL*, x3`.

Dependencies and integration role:

- This depends on LLVM’s AArch64 parser/printer, SVE instruction definitions, Cortex C1Ultra scheduling/resource model, `llvm-mca` reporting, and FileCheck.
- It integrates as a target-specific regression test: if the C1Ultra model changes, or if instruction aliases/formatting change, these expected rows will fail.
- The numeric columns encode resource pressure. For example, many simple SVE ALU ops show repeated `0.17` resource usage, simple predicated loads often show `0.25` load-side pressure, indexed/gather-like forms add extra `0.50` pressure, and multi-register loads scale upward (`ld2*`, `ld3*`, `ld4*`).

Risks:

- Very brittle to output formatting, column ordering, whitespace, and scheduling-model tuning.
- The chunk lacks the file header, `RUN:` lines, CPU feature flags, and resource-name legend, so the exact command and resource-column meanings are not visible here.
- Because this is a large generated-looking expectation table, manual edits are error-prone; small model changes can require broad updates.

Study notes:

- Treat this file as executable documentation for how LLVM currently models C1Ultra SVE throughput/resource use.
- Compare related rows to understand modeling distinctions: scalar-base loads versus vector-indexed loads, ordinary loads versus first-faulting/non-faulting/non-temporal loads, and fixed-width `ld1*` versus structure loads `ld2*`/`ld3*`/`ld4*`.
- The exact instruction spelling matters as much as the numbers; this test also catches assembler/printer canonicalization changes.
