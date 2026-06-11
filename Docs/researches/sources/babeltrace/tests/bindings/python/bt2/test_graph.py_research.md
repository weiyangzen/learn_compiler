# Research: sources/babeltrace/tests/bindings/python/bt2/test_graph.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_graph.py`
- Purpose: validates graph construction, component addition, port connection, interruption, run semantics, listeners, and error propagation.
- Important symbols: base iterator `_MyIter` and many inline source/sink classes specialized per scenario.
- Coverage: graph creation with MIP version checks, default interrupter, `add_component()` argument handling (`params`, `obj`, `logging_level`), `connect_ports()`, explicit interrupters, `run()`/`run_once()` behavior for `Stop`, `TryAgain`, runtime errors, listener callbacks, and failures during component init or listener execution.
- Dependencies: `bt2` and `pytest`; some tests depend on external fixture `dmesg_comp_cls`.
- Integration role: this is the core orchestration test file for the Python graph execution model, covering both control flow and component lifecycle hooks.
- Risks/study notes: run-loop tests encode specific message sequencing and interruption behavior; listener tests assume deterministic callback order for ports created during component init and connection-time hooks; several cases check conversion of Python exceptions into `bt2._Error`, which couples this file to the error machinery tested separately.
