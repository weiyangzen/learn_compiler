# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_query_live.py

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_query_live.py`
Purpose: negative test for query APIs without required parameters. Important symbols: parameterized `test_no_params` over `"sessions"` and `"babeltrace.support-info"`. Integration role: asserts the live source reports a map-parameter validation error through `bt2.QueryExecutor`. Study note: this is narrow but useful for locating query-layer argument validation behavior.
