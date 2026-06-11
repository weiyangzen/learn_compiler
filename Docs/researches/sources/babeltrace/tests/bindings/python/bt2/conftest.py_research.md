# Research: sources/babeltrace/tests/bindings/python/bt2/conftest.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/conftest.py`
- Purpose: shared pytest fixtures for Python `bt2` binding tests.
- Important symbols: fixtures `stream_beginning_msg`, `const_stream_beginning_msg`, `stream_end_msg`, `pkt_beginning_msg`, `const_pkt_beginning_msg`, `pkt_end_msg`, `ev_msg`, `const_ev_msg`, and `def_tc`.
- Dependencies: imports `bt2`, `pytest`, `typing`, and a local `utils` module at fixture call time. The fixtures are thin wrappers over helper constructors such as `utils.ev_msg()` and `utils.def_tc()`.
- Integration role: standardizes mutable vs const message objects and provides a fresh default trace class for many tests.
- Risks/study notes: this file assumes `utils` exposes correctly typed helper factories; heavy use of private `bt2` classes like `_EventMessageConst` means tests intentionally track internal binding surfaces, which may be more brittle than public API tests.
