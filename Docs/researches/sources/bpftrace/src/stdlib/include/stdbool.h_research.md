# Research: sources/bpftrace/src/stdlib/include/stdbool.h

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/include/stdbool.h`
Purpose: bundled `stdbool.h` compatible with C and GNU C++ modes. Important symbols: `__bool_true_false_are_defined`, `bool`, `true`, `false`, and GNU-extension `_Bool` mapping in C++. Dependencies: language mode macros (`__STDC_VERSION__`, `__cplusplus`, `__GNUC__`). Integration role: standard-header coverage for the freestanding stdlib include set. Risks/study notes: semantics intentionally differ across C, C++98, C++11+, and post-C17 C; the file avoids redefining boolean keywords where newer standards already provide them.
