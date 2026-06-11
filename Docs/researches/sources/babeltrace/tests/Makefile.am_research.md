# Research: sources/babeltrace/tests/Makefile.am

Source group: `group-000038-a032b1586a1c`
Grouped report: `Docs/researches/groups/group-000038-a032b1586a1c_research.md`

## `sources/babeltrace/tests/Makefile.am`
- Purpose: automake manifest for the `tests/` subtree; it packages non-built test assets in `EXTRA_DIST`, defines internal test libraries/programs, and wires the Python test entrypoint in `check-local`.
- Important configuration: `AM_CPPFLAGS` always includes `tests/utils`, then conditionally uses vendored or system `Catch2` and `fmt` via `ENABLE_VENDOR_CATCH2`/`ENABLE_VENDOR_FMT`. Shared link sets are centralized in `COMMON_TEST_LDADD`, `LIB_COMMON_TEST_LDADD`, and `GEN_TRACE_LDADD`.
- Build graph: creates helper libs `utils/libtestcommon.la`, `lib/utils/liblib-utils.la`, optional vendored `utils/catch2/libcatch2.la`, plus many `noinst_PROGRAMS` covering C++ common tests, core library tests, plugin tests, CTF writer tests, parameter validation, trace generators, and optional debug-info binaries.
- Integration role: this file is the test harness hub joining Python pytest suites, compiled unit tests, plugin modules built as libtool modules (`-module -avoid-version`), and generated test traces. `lib_test_plugins_CPPFLAGS` and `lib_test_plugin_init_fail_CPPFLAGS` inject build-dir plugin paths into tests.
- Dependencies visible here: internal libraries under `src/`, `ELFUTILS_LIBS` for debug-info tests, `bt-pytest` plus `utils/env.sh` for Python execution, and many packaged `.expect`/`.json`/binary artifacts in `EXTRA_DIST`.
- Risks/study notes: `EXTRA_DIST` is very large and manually curated, so drift is easy; feature-gated tests (`DEV_MODE`, `ENABLE_DEBUG_INFO`, vendored/system deps) mean coverage depends on configure flags; `check-local` assumes environment setup scripts and pytest wrapper exist and are correct.
