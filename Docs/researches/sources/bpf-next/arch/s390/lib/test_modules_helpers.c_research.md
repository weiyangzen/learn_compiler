# Research: sources/bpf-next/arch/s390/lib/test_modules_helpers.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/test_modules_helpers.c`
- Purpose: defines and exports the 10,000 helper functions used by the module relocation selftest.
- Important symbols: `DEFINE_RETURN(i)` returns `1##i - 10000`, yielding numeric `i`, and exports each symbol with `EXPORT_SYMBOL_GPL`.
- Dependencies: macro list from `test_modules.h`, export infrastructure.
- Integration role: creates the relocation-heavy symbol set that the test module imports/calls.
- Risks: compile size and symbol-table volume are intentional here.
- Study notes: the token-pasting trick `1##i - 10000` is how the helpers compute their index without runtime parsing.
