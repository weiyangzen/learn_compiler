# Research: sources/babeltrace/tests/bindings/python/bt2/test_component.py

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/bindings/python/bt2/test_component.py`
- Purpose: tests runtime component-instance properties for user and generic component objects.
- Important symbols: `_create_comp()` helper, inline user component classes, and reusable `_MySink`.
- Coverage: instance `name`, `logging_level`, `_graph_mip_version`, `cls`, `addr`, finalization via `_user_finalize`, and the type of configuration objects passed to source/filter/sink constructors.
- Dependencies: `bt2` and `bt2.component` internals.
- Integration role: checks the bridge between Python-defined component classes and instantiated components inside a graph.
- Risks/study notes: finalization test depends on object destruction timing after `del`; the file intentionally reaches into private configuration types and `_graph_mip_version`, so it is more of an internal ABI test than a pure public API test.
