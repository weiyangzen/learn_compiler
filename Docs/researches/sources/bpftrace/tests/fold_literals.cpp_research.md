# Research: sources/bpftrace/tests/fold_literals.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/fold_literals.cpp`
- Purpose: detailed AST-level tests for `CreateFoldLiteralsPass()` constant folding and compile-time conditional reduction.
- Key symbols: helper `test()` wraps source into a `begin` probe, runs `AllParsePasses()` + fold pass, then validates transformed AST with the matcher DSL from `ast_matchers.h`; cases cover arithmetic, comparison, bitwise/logical ops, string slicing, tuple/array access, ternary, unary, `comptime`, and block collapse.
- Integration/risk/study notes: this is a dense semantic contract for compile-time evaluation, overflow/underflow diagnostics, and cases intentionally left unfused. Because it asserts concrete AST shapes, it is sensitive to even benign optimizer/refactoring changes in expression normalization.
