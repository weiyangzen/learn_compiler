# Research: sources/babeltrace/tests/lib/conds/fc-tc-match-preconds-triggers.cpp

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/lib/conds/fc-tc-match-preconds-triggers.cpp`
- Purpose: registers precondition triggers for field-class creation/composition APIs that require trace-class consistency.
- Key symbols/config: `addFcTcMatchTriggers()` emits cases for static/dynamic arrays, options, variants, and structure members, split by MIP 0-only, MIP 1+-only, and all-version cases. Each closure creates two trace classes and intentionally mixes field classes or field locations from the wrong one.
- Dependencies/integration/risks: depends on `bt2` C++ wrappers, integer range-set helpers, spans, and `fmt`. This file is effectively a matrix of API contracts around ownership/provenance of field classes across MIP generations.
