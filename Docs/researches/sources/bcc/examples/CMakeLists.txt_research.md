# Research: sources/bcc/examples/CMakeLists.txt

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/CMakeLists.txt`
- Purpose: top-level example build/install selector for Python, C++, Lua, networking, and tracing examples.
- Important symbols/deps: installs `hello_world.py`; conditionally adds subdirectories based on `ENABLE_CLANG_JIT` and `ENABLE_USDT`.
- Integration/risk/study: examples are feature-gated to match build capabilities, so this file mirrors high-level capability partitioning of the main project.
