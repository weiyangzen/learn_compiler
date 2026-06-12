# Research: sources/distcc/Makefile.in

## Purpose
`Makefile.in` is distcc’s hand-maintained top-level build, test, distribution, installation, and uninstall script template. `configure` substitutes Autoconf variables into it to produce the operational `Makefile`.

## Important APIs/Data Structures
- Variable blocks define package metadata, compiler flags, installation prefixes, source lists, Python include-server sources, docs, test files, and distribution contents.
- Core targets include `all`, `include-server`, `dist`, `distcheck`, `check`, `maintainer-check`, `install`, `install-include-server`, and matching uninstall targets.
- `include-server_builddir`, `bench_PY`, `include_server_PY`, `include_server_SRC`, and `check_include_server_PY` connect Python packaging and tests to the C build.
- `RESTRICTED_PATH` and `DISTCC_INSTALLATION` are control variables for test and installcheck isolation.

## Control Flow
After `configure` substitution, `all` builds binaries, the generated `pump` script, and the Python include server. Pattern rule `.c.o` compiles C sources with configured flags. The include-server target delegates to `include_server/setup.py` and passes version, source dir, and preprocessor flags. Dist targets stage release files, tarballs, and `distcheck` out-of-tree validation. Check targets run compiled test programs, Python integration tests, include-server unit tests through `find_c_extension.sh`, and optional pump/lzo/valgrind variants. Install targets copy binaries, docs, manpages, config files, and Python artifacts, with special post-processing to rewrite the installed `pump` script to the final `include_server.py` path.

## Dependencies
- GNU make, shell, compiler toolchain, gzip/bzip2/tar, sed, python, and Autoconf-generated files.
- Python distutils/setuptools path via `include_server/setup.py`.
- Test scripts under `test/` and include-server tests under `include_server/`.

## Integration Points
- Central junction between `configure.ac`, C sources, Python include-server packaging, generated `pump`, tests, benchmarks, and packaging helpers.
- The `find_c_extension.sh` call is the bridge from build output layout to Python test import paths.
- `showpaths` is invoked from `configure.ac` finalization to report resolved install destinations.

## Risks
- The file mixes build, packaging, and test orchestration, so small edits can have wide blast radius.
- Several targets rely on shell quoting, path rewriting, and assumptions about distutils record output.
- Python support is optional at configure time, so feature coverage can silently narrow if `PYTHON` is missing.
- There are known TODO comments around include-server existence checks and install/test logic, indicating fragile areas.

## Test/Build Signals
This file defines the primary signals: `make`, `make check`, `make maintainer-check`, `make distcheck`, `make installcheck`, and specialized `lzo-check`, `valgrind-check`, and pump-mode test targets. Successful traversal of these targets is the strongest indicator that source, packaging, and Python extension integration still align.
