# Research: sources/bpftrace/tests/control_flow_analyser.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/control_flow_analyser.cpp`
- Purpose: smoke-tests control-flow analysis on subprogram returns.
- Key symbols: runs `AllParsePasses()` with mock type metadata/function info; cases cover simple returns, nested `if/else`, and `void` functions.
- Integration/risk/study notes: coverage is minimal and currently positive-path only. It establishes that parse-pass bundles include control-flow validation for subprograms, but it does not probe missing-return failures or loop-heavy paths.
