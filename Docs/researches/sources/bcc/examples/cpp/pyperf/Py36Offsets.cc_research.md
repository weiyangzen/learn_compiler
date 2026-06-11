# Research: sources/bcc/examples/cpp/pyperf/Py36Offsets.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/pyperf/Py36Offsets.cc`
- Purpose: hard-coded CPython 3.6 object layout offsets for Python stack profiling.
- Important symbols/deps: exports `kPy36OffsetConfig` containing offsets for `PyObject`, `PyTypeObject`, `PyThreadState`, `PyFrameObject`, `PyCodeObject`, tuple internals, and string layout.
- Integration/risk/study: this is ABI-sensitive data, not logic; correctness depends on exact CPython 3.6 memory layout assumptions, so it is the first place to audit when profiler output is wrong on different Python builds.
