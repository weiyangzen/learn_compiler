# Research: sources/babeltrace/tests/plugins/flt.utils.muxer/test_clock_compat.py

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/plugins/flt.utils.muxer/test_clock_compat.py`
- Purpose/key symbols: Systematic compatibility matrix for muxer clock-class handling across MIP 0 and 1. Key symbols are `_MsgType`, `_TestSourceData`, `_TestSourceIter`, `_run_graph()`, `_should_skip()`, and many clock-class factory helpers.
- Dependencies/integration: Builds synthetic Python source components, connects them to the real muxer and dummy sink, and inspects raised `bt2._Error` causes for compatibility diagnostics.
- Risks/study notes: Encodes subtle ordering assumptions: first source must win the muxer ordering, so some combinations are skipped when message shape would force the opposite. Error-message prefixes are part of the asserted API contract.
