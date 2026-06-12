# Research: sources/cmake/Utilities/Sphinx/CMakeLists.txt

## Purpose
This CMakeLists file is the build orchestrator for CMake’s Sphinx documentation subtree. It supports standalone documentation builds, top-level integrated builds, multiple output formats, installation rules, and several post-processing steps required for Qt Help and cmake.org publication.

## Important APIs/Data Structures
- Boolean options `SPHINX_INFO`, `SPHINX_MAN`, `SPHINX_HTML`, `SPHINX_SINGLEHTML`, `SPHINX_LINKCHECK`, `SPHINX_QTHELP`, `SPHINX_LATEXPDF`, `SPHINX_TEXT`, and `SPHINX_INCLUDE_IN_ALL` define the build matrix.
- `SPHINX_EXECUTABLE`, `SPHINX_FLAGS`, and per-format `doc_formats`/`doc_<format>_opts` variables drive command construction for `sphinx-build`.
- Generated config variables such as `conf_version`, `conf_release`, `conf_baseurl`, and `conf_cmakeorg` are written into `conf.py` via `configure_file`.
- Per-format command lists like `html_pre_commands`, `qthelp_post_commands`, and `texinfo_post_commands` provide hook points around the core build invocation.

## Control Flow
- If invoked standalone, the file bootstraps a minimal project by discovering `CMake_SOURCE_DIR`, loading version/install helper modules, and defining a stub `CMake_OPTIONAL_COMPONENT` macro.
- It returns early when no Sphinx output format is enabled, and hard-fails if documentation was requested but `sphinx-build` is missing.
- The file configures Sphinx metadata, collects enabled output formats, adds format-specific prerequisite checks such as `makeinfo`, `Python`, or `qhelpgenerator`, and appends pre/post command hooks where needed.
- A `foreach(format ...)` loop constructs one symbolic custom command output per enabled format, optionally redirects logs to `build-<format>.log`, chooses builder mode (`-b`) versus make mode (`-M latexpdf`), and chains commands through `DEPENDS` to serialize local builds when appropriate.
- It groups those outputs under a `documentation` custom target, optionally depends on core executables, short-circuits for the `cmake.org` publication case, and otherwise installs generated man/html/singlehtml/qthelp/pdf artifacts into the standard documentation destinations.

## Dependencies
- It depends on CMake modules included from the main source tree for version, copyright, install destinations, and launcher behavior.
- External tools are conditional dependencies: `sphinx-build` always when documentation is enabled, `makeinfo` for info output, Python and `qhelpgenerator` for qthelp, and a LaTeX toolchain behind Sphinx’s `latexpdf` builder.
- The file also depends on helper scripts in the same directory such as `apply_qthelp_css_workaround.cmake`, `fixup_qthelp_names.cmake`, `create_identifiers.py`, and `tutorial_archive.cmake`.

## Integration Points
- It is the central integration layer between the source documentation tree under `Help/`, the custom Sphinx domain module `cmake.py`, generated `conf.py`, and CMake’s installation layout.
- The `CMake_SPHINX_CMAKE_ORG` path injects publication-specific behavior such as Google Analytics, version switching, archive generation, and copying `CMake.qch` into the HTML tree.
- The `CMake_SPHINX_DEPEND_ON_EXECUTABLES` option links documentation generation to built tools (`cmake`, `ccmake`, `cmake-gui`, `cpack`, `ctest`) so help text extracted at build time stays in sync.

## Risks
- The file is configuration-dense, so subtle option interactions can produce missing formats, wrong log routing, or incorrect serialization across builders.
- Several post-processing steps rely on exact output layouts from Sphinx or Qt tooling; upstream changes can break qthelp generation after the main Sphinx run succeeds.
- Standalone and integrated build modes share one script, which increases the chance of regressions when one path changes assumptions about imported variables or helper modules.

## Test/Build Signals
- Each enabled format produces a symbolic `doc_format_<format>` output and usually a concrete artifact directory or file under the current binary tree.
- When build-log redirection is enabled, `Utilities/Sphinx/build-<format>.log` becomes the first place to inspect failures.
- Successful installation of generated artifacts and correct console echoes for HTML/linkcheck/qthelp outputs are strong end-to-end signals.
