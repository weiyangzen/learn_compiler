# Research: sources/bcc/tools/lib/CMakeLists.txt

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/CMakeLists.txt`
- Purpose: install rules for helper scripts and text docs under `share/bcc/tools/lib` and `share/bcc/tools/doc/lib`.
- Important symbols/config: `file(GLOB PY_FILES *.py)` and `install(PROGRAMS ... RENAME ${FIL_WE})` drop the `.py` extension on installed helper executables.
- Dependencies/integration: shell wrappers in `tools/` expect these helpers under a `lib/` directory.
- Risks/study notes: glob-based installs are convenient but can unintentionally pick up new files; `.txt` docs exclude `CMakeLists.txt` explicitly.
