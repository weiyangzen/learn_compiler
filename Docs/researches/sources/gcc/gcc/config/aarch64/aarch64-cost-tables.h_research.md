# Research: sources/gcc/gcc/config/aarch64/aarch64-cost-tables.h

## Purpose
This header provides static `cpu_cost_table` definitions for AArch64 cores that do not reuse the generic AArch32/AArch64 mixed cost tables from the ARM side. It is a data-only tuning file: GCC’s AArch64 cost model can point at one of these constants to price ALU operations, loads/stores, scalar FP work, and vector work for specific microarchitectures.

## Important APIs/Data Structures
`cpu_cost_table` comes from `config/arm/aarch-cost-tables.h` and is instantiated here as named constants such as `qdf24xx_extra_costs`, `thunderx_extra_costs`, `thunderx2t99_extra_costs`, `thunderx3t110_extra_costs`, `tsv110_extra_costs`, `hip12_extra_costs`, `a64fx_extra_costs`, `ampere1_extra_costs`, `ampere1a_extra_costs`, and `ampere1b_extra_costs`. Each table is organized into nested substructures for ALU, multiply/divide by mode, load/store, FP costs by precision, and vector costs. Most numeric entries are encoded with `COSTS_N_INSNS`.

## Control Flow
There is no executable control flow in this file. The effective “flow” is selection by other AArch64 tuning code at compiler startup or target option parsing time. Once selected, downstream costing hooks read fields from the chosen table to guide instruction selection, if-conversion, vectorization profitability, and addressing decisions.

## Dependencies
The only direct include is `config/arm/aarch-cost-tables.h`, which defines the structure layout and `COSTS_N_INSNS` macro used throughout the initializers. The file therefore depends heavily on that ABI staying stable.

## Integration Points
This header is consumed by AArch64 target tuning code that binds a core name or tune profile to one of these tables. The JSON tuning files in this same directory mirror many of the same structural fields, so the schema/generator path and this static table path describe parallel representations of similar cost concepts.

## Risks
Because the file is pure initializer data, the main risk is semantic drift: a struct layout change upstream can silently invalidate field ordering if this file is not updated in lockstep. The large number of literal values also makes copy/paste regressions plausible. A second risk is stale microarchitecture tuning: incorrect cost weights degrade optimization quality without producing obvious functional failures.

## Test/Build Signals
Build success mainly proves that the initializer shapes still match `cpu_cost_table`. There are no self-checks or assertions here. Useful signals would be target build coverage for all referenced cores and performance regression tests that exercise instruction costing, especially for vector and divide-heavy code.
