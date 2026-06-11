# Research: sources/bcc/tools/CMakeLists.txt

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tools/CMakeLists.txt`
- Purpose: installs BCC tools and supporting docs/scripts.
- Important symbols/configuration: `file(GLOB ...)` over `*.c`, `*.py`, `*.sh`, `*.txt`; Python tools installed without `.py` suffix; most shell scripts are postprocessed to remove `.py -l` fragments before install.
- Dependencies: CMake install rules, subdirectories `lib` and `old`.
- Integration role: packaging layer that shapes the installed CLI surface tested by `test_tools_smoke.py`.
- Risks: broad `GLOB` usage can hide accidental file additions/removals. The shell-script content rewrite is string-based and fragile.
- Study notes: important for understanding why installed tool names differ from source filenames.
