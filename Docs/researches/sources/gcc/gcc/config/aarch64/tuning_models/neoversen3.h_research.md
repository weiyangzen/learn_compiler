# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversen3.h

## Purpose
Defines the Neoverse N3 tuning profile with custom fixed-width `SVE_128` vector costs and updated issue widths compared with N2.

## Important APIs/Data Structures
Exports `neoversen3_regmove_cost`, `neoversen3_advsimd_vector_cost`, `neoversen3_sve_vector_cost`, scalar/Advsimd/SVE issue descriptors, `neoversen3_vec_issue_info`, `neoversen3_vector_cost`, and `neoversen3_tunings`.

## Control Flow
The file is declarative. It raises reassociation widths and changes several reduction/issue values relative to N2 while keeping modern Neoverse fusion and no dispatch callback.

## Dependencies
Depends on `generic.h`, `generic_armv9_a_addrcost_table`, and external `cortexa76_extra_costs`.

## Integration Points
This is the N3 tune entry for vectorizer and scheduler heuristics and conceptually parallels `neoversev3.h`, but without V-series dispatch scheduling integration.

## Risks
Near-duplication with V3-like models increases maintenance risk. Small numeric drifts in issue widths or reduction costs can produce hard-to-explain vectorization differences.

## Test/Build Signals
Signals are `-mcpu=neoversen3` regressions, vector-cost dumps, and compile coverage of the issue-info structures.
