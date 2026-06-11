# Research: sources/bcc/src/CMakeLists.txt

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/CMakeLists.txt`
Top-level source subtree build switchboard. It toggles RTTI via `ENABLE_RTTI`, exports current source/binary dirs as include roots, skips `cc` when `PYTHON_ONLY` is set, and only adds `python`/`lua` when `ENABLE_CLANG_JIT` is enabled. Integration role is coarse feature gating for native vs language bindings. Study note: the tree is explicitly organized around the Clang JIT path; `python`/`lua` are not unconditional bindings.
