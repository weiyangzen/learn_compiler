# Research: sources/elfutils/tests/funcretval_test.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/funcretval_test.c`
Purpose: large ABI fixture covering scalar, complex, vector, homogeneous floating-point aggregate, homogeneous vector aggregate, and mixed aggregate return types. Important symbols/config: many `fun_*` functions, optional `FLOAT128`, optional `AARCH64_BUG_1032854` exclusion, and deliberately broad type taxonomy. Dependencies/integration: input corpus for return-value-location testing across architectures. Risk: behavior is architecture-ABI dependent by design. Study note: this is the key specimen file for understanding the scope elfutils expects `dwfl_module_return_value_location` to handle.
