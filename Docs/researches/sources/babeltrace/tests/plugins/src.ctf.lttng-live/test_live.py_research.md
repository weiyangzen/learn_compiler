# Research: sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_live.py

Source group: `group-000042-c5c0e27f3245`
Grouped report: `Docs/researches/groups/group-000042-c5c0e27f3245_research.md`

## `sources/babeltrace/tests/plugins/src.ctf.lttng-live/test_live.py`
Purpose: end-to-end pytest coverage for the mock relay plus the `src.ctf.lttng-live` component. Important symbols: `_lttng_live_server()` context manager, `_convert_attach()` helper, and tests for session listing, attach/consume flows, ordering parity with `src.ctf.fs`, stored-values metadata growth, delayed new streams, and invalid metadata handling. Dependencies/integration: uses `bt2`, `mctf`, `pytest`, `bt_tests_utils`, and `LttngLiveServerProcess`; several tests generate traces at runtime before serving them. Risks/study notes: these tests are the best index of intended server semantics; they also show protocol-version expectations (`max_minor_version`, MIP version) and cleanup behavior when clients fail to disconnect cleanly.
