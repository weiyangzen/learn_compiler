# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc_helper.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc_helper.py`
Purpose: small helper library for categorizing tests and printing them. Important symbols are `get_categorized_testlist`, `get_unique_item`, `get_test_categories`, `list_test_cases`, `list_categories`, and `print_test_case`. Integration role: used by `tdc.py` for selection/listing/UI functions, not for execution semantics. Risks/study notes: logic is simple and side-effect free; the main study value is that category handling preserves encounter order instead of sorting.
