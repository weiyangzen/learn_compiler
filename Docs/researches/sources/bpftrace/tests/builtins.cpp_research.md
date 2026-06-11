# Research: sources/bpftrace/tests/builtins.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/builtins.cpp`
- Purpose: semantic tests for builtin restrictions enforced by `CreateBuiltinsPass()`.
- Key symbols: helper `test()` injects `MockBPFfeature` and runs parse + attachpoint parse + builtins pass; cases cover `ctx`, `args`, `__builtin_retval`, `argN`, and `__builtin_func`.
- Integration/risk/study notes: this encodes the probe-type matrix for builtin legality and a feature-gated kernel helper check for `__builtin_func`. Risks are diagnostic-string churn and one likely namespace typo (`buitins`) that is harmless but notable.
