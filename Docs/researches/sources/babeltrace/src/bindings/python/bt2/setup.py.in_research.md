# Research: sources/babeltrace/src/bindings/python/bt2/setup.py.in

Source group: `group-000009-33f79294dccc`
Grouped report: `Docs/researches/groups/group-000009-33f79294dccc_research.md`

## `sources/babeltrace/src/bindings/python/bt2/setup.py.in`
- Purpose: build/install script template for the `bt2` Python extension module.
- Important symbols/configuration: switches to `setuptools` for Python >= 3.12, monkeypatches install schemes on Python >= 3.10, overrides `sysconfig.get_config_vars()` for custom `LDSHARED`, handles MinGW path conversion, and defines `custom_build_ext` to force the C++ compiler/flags for shared-object builds.
- Dependencies/integration: builds `bt2._native_bt` from `bt2/native_bt.cpp` plus `logging.cpp`, links against `babeltrace2`, `glib-2.0`, and several in-tree static libraries. It also warns when the final install path is missing from `sys.path`.
- Risks/study notes: environment variables `CC`, `CXX`, `CPPFLAGS`, `CXXFLAGS`, and `LDFLAGS` are assumed present in key paths. The build behavior is intentionally distro/toolchain-specific, especially for Debian Python schemes and MinGW.
