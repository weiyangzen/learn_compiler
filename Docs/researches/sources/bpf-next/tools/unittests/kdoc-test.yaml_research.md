# Research: sources/bpf-next/tools/unittests/kdoc-test.yaml

Source group: `group-004679-6eb209e02bd8`
Grouped report: `Docs/researches/groups/group-004679-6eb209e02bd8_research.md`

## `sources/bpf-next/tools/unittests/kdoc-test.yaml`
- Purpose: canonical test corpus for kernel-doc parser/output behavior, including functions, variables, structs, tables, ASCII-art, exports, and annotation-heavy signatures.
- Important symbols/config: each entry supplies `source` plus expected parser items and/or man/rst output; later cases exercise transforms for annotations like `__guarded_by`, `LIST_HEAD`, `__cond_acquires`, and struct/variable formatting edge cases.
- Dependencies/integration: loaded dynamically by `test_kdoc_parser.py` and validated by `test_kdoc_test_schema.py`; also indirectly tests transform rules used by kernel-doc Python code in `tools/lib/python/kdoc`.
- Risks/study notes: many expected `man` outputs normalize timestamps/months, so output generators must be date-insensitive or tests must scrub dates; the corpus includes known oddities like struct-group regex limitations and lock annotation stripping, making it a good map of supported parser heuristics rather than formal C semantics.
