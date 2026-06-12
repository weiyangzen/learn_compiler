# Research: sources/automake/m4/python.m4

## Purpose
`python.m4` discovers a usable Python interpreter, validates version requirements, and computes install directories for pure-Python and extension-module files in a way that tracks modern `sysconfig` behavior while remaining compatible with older Python releases.

## Important APIs/Data Structures
- Public macros: `AM_PATH_PYTHON([MINIMUM-VERSION], ...)` and `AM_PYTHON_CHECK_VERSION(PROG, VERSION, ...)`.
- Key substitutions: `PYTHON_VERSION`, `PYTHON_PLATFORM`, `PYTHON_PREFIX`, `PYTHON_EXEC_PREFIX`, `pythondir`, `pkgpythondir`, `pyexecdir`, and `pkgpyexecdir`.
- Cache variables include `am_cv_pathless_PYTHON`, `am_cv_python_version`, `am_cv_python_platform`, `am_cv_python_prefix`, `am_cv_python_exec_prefix`, `am_cv_python_pythondir`, and `am_cv_python_pyexecdir`.
- Embedded Python snippets implement version comparisons and installation-path discovery using `sysconfig` or `distutils.sysconfig`.

## Control Flow
- The macro first finds a Python interpreter, either any supported Python or one satisfying a minimum version.
- If no acceptable interpreter exists, it runs the user-specified not-found action or errors by default.
- Once an interpreter exists, it queries version and platform, processes optional prefix overrides or `--with-python-sys-prefix`, then computes purelib and platlib installation directories through embedded Python code.
- Finally it substitutes package-specific subdirectories and runs the caller's success action.

## Dependencies
- Depends on a real Python interpreter plus Autoconf cache and path-probe macros.
- Uses embedded Python snippets that account for `sysconfig` availability, CPython 2.7 virtualenv quirks, and Debian scheme differences.
- Complements the runtime bytecode helper `sources/automake/lib/py-compile`.

## Integration Points
- Downstream Automake variables like `python_PYTHON`, `pkgpython_PYTHON`, and extension-module install paths rely on these substitutions.
- `py-compile` handles install-time byte-compilation after this macro establishes interpreter and directory semantics.
- Installed via `m4/local.mk` as part of Automake's public macro set.

## Risks
- Python packaging conventions vary by version and distro, so directory-detection logic is inherently a compatibility hotspot.
- The macro contains embedded Python and shell plus multiple override layers, making bugs hard to reason about.
- Old Python support remains in the interpreter list, which increases maintenance surface.

## Test/Build Signals
- Configure should report the chosen interpreter, its version, platform, and derived install directories.
- Builds that install both pure Python files and extension modules into the correct prefixes are the integration signal.
- Minimum-version checks should fail early and explicitly when the interpreter is too old.
