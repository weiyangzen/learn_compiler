# Research: sources/bpf-next/tools/unittests/test_tokenizer.py

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/unittests/test_tokenizer.py`
- Purpose: dynamic unittest suite for `kdoc.c_lex.CTokenizer` tokenization and its special trimming of `/* private: */ ... /* public: */` regions.
- Important symbols/config: `tokens_to_list()` ignores space tokens for comparisons; `TESTS_TOKENIZER` covers token kinds, nesting levels, and illegal-token logging; `TESTS_PRIVATE` covers balanced/unbalanced private regions, nested structs, and `struct_group_tagged` cases; `build_test_class()` constructs unittest classes from the test tables.
- Dependencies/integration: imports `CToken`/`CTokenizer` and `run_unittest`; complements parser tests by validating the lower-level lexical/visibility preprocessing stage.
- Risks/study notes: private/public trimming behavior is highly heuristic and syntax-sensitive; dynamic class generation means test names come directly from dict keys, which is concise but harder to grep than static methods.
