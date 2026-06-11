# Research: sources/babeltrace/tests/cli/test_packet_seq_num.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_packet_seq_num.py`
- Purpose: tests warnings about lost packets inferred from packet sequence numbers.
- Key symbols/config: `test_no_lost()` asserts warning absence; `test_lost()` extracts counts from `stderr` with regex `WARNING: Tracer discarded (\d+) packet`.
- Dependencies/integration/risks: depends on regex and CLI utils. This encodes warning text and count aggregation order; a wording change or different warning grouping would break tests even if semantics remain correct.
