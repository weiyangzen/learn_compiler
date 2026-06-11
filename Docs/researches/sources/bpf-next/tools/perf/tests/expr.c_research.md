# Research: sources/bpf-next/tools/perf/tests/expr.c

Source group: `group-004538-117c0162377f`
Grouped report: `Docs/researches/groups/group-004538-117c0162377f_research.md`

## `sources/bpf-next/tools/perf/tests/expr.c`
- Purpose: regression suite for perf’s expression parser, evaluator, and identifier-discovery logic used by metric formulas.
- Key symbols: `test_ids_union()` checks `ids__union`; `test()` wraps `expr__parse`; `test__expr()` covers arithmetic, conditionals, float/scientific notation, boolean/bitwise short-circuiting, `d_ratio`, topology constants (`#num_cpus`, `#num_dies`, etc.), `source_count`, `strcmp_cpuid_str`, and `has_event`.
- Dependencies/integration: relies on `expr_parse_ctx`, `hashmap`, CPU topology helpers, `smt_on()`, `core_wide()`, and runtime cpuid helpers; also validates `expr__find_ids()` escape handling for commas, dashes, and runtime substitution.
- Risks/study notes: many assertions depend on host topology and cpuid string shape; behavior around `#system_tsc_freq` is architecture-specific, and the tests deliberately encode optimizer behavior such as constant folding and dead-ID elimination.
