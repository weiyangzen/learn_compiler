# Research: sources/bcc/tools/old/CMakeLists.txt

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/CMakeLists.txt`
Purpose: install wrapper for legacy tools under `share/bcc/tools/old` while stripping `.py` suffixes from installed program names. Important symbols/config: `file(GLOB PY_FILES *.py)`, `get_filename_component(... NAME_WE)`, `install(PROGRAMS ... RENAME ...)`. Dependencies/integration: plugs these archived scripts into CMake packaging without per-file declarations. Risks/study notes: `GLOB` is convenient but can miss regeneration semantics in some CMake workflows; install name loses extension, so runtime assumptions should use basename executables.
