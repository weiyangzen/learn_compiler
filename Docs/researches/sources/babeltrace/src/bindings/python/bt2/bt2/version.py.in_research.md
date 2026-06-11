# Research: sources/babeltrace/src/bindings/python/bt2/bt2/version.py.in

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/version.py.in`
- Purpose: packaging template that injects `@PACKAGE_VERSION@` into `bt2.__version__`.
- Integration/risks: generated at build/configure time; no logic beyond build-time substitution.
