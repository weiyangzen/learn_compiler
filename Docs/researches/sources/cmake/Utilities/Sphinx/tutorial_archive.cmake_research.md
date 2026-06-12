# Research: sources/cmake/Utilities/Sphinx/tutorial_archive.cmake

## Purpose
This CMake script assembles the downloadable tutorial source archive published with the CMake documentation and emits the small reStructuredText include fragment that links to it from the tutorial index.

## Important APIs/Data Structures
- `version` is a required cache/script variable supplied via `-Dversion=` and is used to derive `archive_name`.
- `help_dir` points at `Help`, while `${CMAKE_CURRENT_BINARY_DIR}/${archive_name}` is the temporary staging tree copied from `Help/guide/tutorial/`.
- The generated outputs are `Help/_generated/${archive_name}.zip` and `Help/guide/tutorial/include/source.rst`.

## Control Flow
- The script fails immediately with `message(FATAL_ERROR)` if `version` is not provided.
- It computes the archive name, normalizes the Help directory path, and copies tutorial source material into a temporary staging directory while excluding `.rst` files and the existing `include` directory.
- It writes a `README.txt`, archives the staged tree into a zip file under `Help/_generated`, writes the replacement snippet consumed by the tutorial index, and finally deletes the temporary build tree.

## Dependencies
- It depends on the tutorial examples living under `Help/guide/tutorial/` with a structure matching the copy and exclude rules.
- It uses only built-in CMake file commands, so there are no external tool dependencies.

## Integration Points
- `Utilities/Sphinx/CMakeLists.txt` invokes this script before HTML/qthelp builds for the `cmake.org` documentation configuration.
- The generated `source.rst` snippet is a direct inclusion point for the tutorial documentation content.

## Risks
- The exclude patterns are layout-sensitive; if tutorial content moves, the archive may miss files or accidentally include documentation sources.
- Because the script writes into `Help/_generated` and `guide/tutorial/include`, stale outputs can persist if the script is skipped in a later build configuration.

## Test/Build Signals
- Successful creation of the zip archive and the `source.rst` include are the primary outputs to verify.
- Documentation builds that render a working `:download:` link to the archive are the best end-to-end signal.
