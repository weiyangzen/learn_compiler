# Research: sources/gcc/contrib/jit-coverage-report.py

## Purpose
This reporting script measures test coverage of the `libgccjit` C API by checking which exported symbols appear in JIT tests and which symbols appear unused.

## Important APIs/data structures
The main functions are `parse_map_file`, `parse_test_case`, and `find_test_cases`. `api_syms` is built from `gcc/jit/libgccjit.map`; `syms_in_test_cases` maps each test path to the list of identifier-like tokens extracted from that file; `uses` is a `Counter` of per-symbol usage counts.

## Control flow
The script parses the linker map to collect exported symbol names, glob-matches `gcc/testsuite/jit.dg/*.[ch]`, tokenizes each test case with a broad identifier regex, and then for every API symbol counts literal identifier occurrences across all test files. It prints a detailed section per symbol, followed by a histogram table sorted by descending count.

## Dependencies
Depends on Python, the presence of `gcc/jit/libgccjit.map`, and the JIT testsuite path layout.

## Integration points
Useful for maintainers of `libgccjit` and its testsuite to spot missing direct API coverage and prioritize new tests.

## Risks
Coverage is lexical, not semantic. A symbol is considered “used” if its name appears as an identifier token, which can overcount comments or unrelated identifiers and undercount indirect coverage paths.

## Test/build signals
The output itself is the signal: per-symbol usage listings and a final `SYMBOL / USES / HISTOGRAM` table, with `NEVER USED` and `UNUSED` highlighting gaps.
