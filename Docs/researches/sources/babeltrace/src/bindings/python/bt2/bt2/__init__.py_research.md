# Research: sources/babeltrace/src/bindings/python/bt2/bt2/__init__.py

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/__init__.py`
- Purpose: package initializer that fixes Windows DLL search behavior, re-exports the Python API surface, and initializes/shuts down the native binding runtime.
- Important symbols: massive re-export table from submodules, Windows `os.add_dll_directory` loop, `_init_and_register_exit()` calling `native_bt.bt2_init_from_bt2()` and registering `bt2_exit_handler`.
- Dependencies/integration: central integration point between pure-Python wrappers and the SWIG-generated `native_bt` module. The package surface is curated by deleting helper module names from `globals()`.
- Risks/study notes: import-time side effects are deliberate and necessary. This file is lint-exempt because it performs setup-before-import and many unused re-exports.
