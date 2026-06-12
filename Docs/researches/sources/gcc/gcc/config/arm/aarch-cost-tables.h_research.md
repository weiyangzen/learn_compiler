# Research: sources/gcc/gcc/config/arm/aarch-cost-tables.h

## Purpose
`aarch-cost-tables.h` instantiates shared cost-model data for ARM/AArch64 tuning. It provides concrete `cpu_cost_table` objects that estimate extra RTL costs for ALU, multiply, memory, floating-point, and vector operations on several microarchitectures.

## Important APIs/data structures
- Defines six `const struct cpu_cost_table` instances: `generic_extra_costs`, `cortexa53_extra_costs`, `cortexa57_extra_costs`, `cortexa76_extra_costs`, `exynosm1_extra_costs`, and `xgene1_extra_costs`.
- Each table fills nested `alu`, `mult`, `ldst`, `fp`, and `vect` substructures declared in `aarch-common-protos.h`.
- Cost fields are expressed with `COSTS_N_INSNS (N)` or plain integers for register-count thresholds in LDM/STM modeling.
- The tables model differences such as integer divide latency, shift/register-shift penalties, unaligned load/store cost, FP widen/narrow costs, and vector multiply throughput.

## Control flow
- This header contains data, not executable logic.
- The practical flow is that tuning code elsewhere selects one of these tables for the active CPU and uses its numbers during instruction costing, if-conversion heuristics, and other profitability decisions.

## Dependencies
- Depends on `struct cpu_cost_table` and nested structures from `aarch-common-protos.h`.
- Depends on `COSTS_N_INSNS` being defined by the surrounding GCC backend compilation context.

## Integration points
- Shared by ARM and AArch64 cost-selection logic, which can reuse a common table schema while picking different CPU entries.
- Encodes cross-target tuning knowledge in one place instead of scattering constants through multiple cost functions.
- The data here directly influences instruction selection and scheduling profitability heuristics, even though it does not emit code itself.

## Risks
- Cost tables are heuristic and architecture-sensitive; stale values can cause widespread performance regressions without causing functional failures.
- Because the file is a header of definitions rather than declarations, inclusion discipline matters to avoid multiple-definition problems.
- The comments indicate that some costs are "additional" over a baseline instruction cost; misinterpreting that convention would skew all comparisons.

## Test/build signals
- Build-time validation comes from successful compilation and linking of whichever translation units include these definitions.
- Performance-oriented benchmark and codegen-diff tests are the real signal, since incorrect values rarely break correctness but can harm generated code quality substantially.
