# Research: sources/babeltrace/src/bindings/python/bt2/Makefile.am

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/bindings/python/bt2/Makefile.am`
- Purpose: Automake rules for generating, building, installing, and uninstalling Python `bt2` bindings via SWIG and `setup.py`.
- Important symbols/config: `SWIG_INTERFACE_FILES`, copied pure-Python modules, generated deps (`native_bt.cpp`, `version.py`, `setup.py`), warning suppressions for generated code, `BUILD_FLAGS`, and install handling split for Python `<3.12` vs `>=3.12`.
- Dependencies/integration: depends on SWIG, Python, libbabeltrace2, static convenience libs, and GLib/Python flags. It bridges Automake with Distutils/Setuptools build flows rather than libtool for the extension module.
- Risks/study notes: mixed in-tree/out-of-tree copy logic and manual uninstall via recorded file list are fragile but practical. Warning suppressions document known SWIG/Python header noise.
