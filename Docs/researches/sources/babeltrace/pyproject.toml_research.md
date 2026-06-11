# Research: sources/babeltrace/pyproject.toml

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/pyproject.toml`
- Purpose: central Python tooling config for `black`, `isort`, `pyright`, `pytest`, and `coverage`.
- Dependencies/integration: scopes Python source formatting to bindings/tests, excludes generated/vendor files, defines pytest discovery and a feature marker (`needs_lttng_utils_plugin`), and narrows coverage to built Python binding artifacts.
- Risks/study notes: coverage targets `src/bindings/python/bt2/build/build_lib/bt2/*.py`, so coverage assumes the packaging/build layout rather than source-tree modules directly.
