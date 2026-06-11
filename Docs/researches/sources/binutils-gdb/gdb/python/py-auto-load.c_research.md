# Research: sources/binutils-gdb/gdb/python/py-auto-load.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-auto-load.c`
- Adds Python-specific auto-load controls for script loading from executables/shared libraries.
- Important symbols: `auto_load_python_scripts`, `gdbpy_auto_load_enabled`, `show_auto_load_python_scripts`, `info_auto_load_python_scripts`, and initializer `gdbpy_initialize_auto_load`.
- Dependencies: GDB CLI command registration (`add_setshow_boolean_cmd`, `add_cmd`, `add_info`), auto-load framework, `extension_language_python`.
- Integration role: hooks Python extension loading into GDB’s generic auto-load policy and exposes `set/show/info auto-load python-scripts`.
- Risk/study note: source explicitly flags security implications for untrusted inferiors; deprecated aliases are still supported and must remain behaviorally identical.
