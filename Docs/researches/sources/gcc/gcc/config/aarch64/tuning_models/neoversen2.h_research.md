# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversen2.h

## Purpose
Defines the Neoverse N2 tuning profile with custom AdvSIMD/SVE costs and per-class issue-width information for fixed-width `SVE_128`.

## Important APIs/Data Structures
Exports `neoversen2_regmove_cost`, `neoversen2_advsimd_vector_cost`, `neoversen2_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `neoversen2_vec_issue_info`, `neoversen2_vector_cost`, and `neoversen2_tunings`.

## Control Flow
Initializer-only logic sets modern Neoverse fusion, issue rate 5, `SVE_128`, and tune flags for VL constant CSE, matched throughput, and avoiding predicate RMW.

## Dependencies
Depends on `generic.h`, `generic_armv9_a_addrcost_table`, and external `cortexa76_extra_costs`.

## Integration Points
This profile is a fixed-width Neoverse model feeding vectorizer/scheduler heuristics without the extra dispatch-constraint callback that `neoversev2.h` adds.

## Risks
As with other modern vector models, the issue widths and reduction costs are high-leverage. The N2/V2 naming proximity also increases maintenance risk if the wrong donor assumptions are copied between them.

## Test/Build Signals
Signals are N2-specific codegen regressions and vector cost-model tests for fixed 128-bit SVE behavior.
