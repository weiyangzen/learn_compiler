# Research: sources/babeltrace/src/Makefile.am

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/Makefile.am`
- Purpose: primary Automake definition for building Babeltrace libraries, plugins, generated parser/lexer artifacts, optional Python support, and pkg-config metadata.
- Dependencies/integration: orchestrates many optional features (`ENABLE_PYTHON_BINDINGS`, `ENABLE_VENDOR_FMT`, `ENABLE_DEBUG_INFO`, `ENABLE_BUILT_IN_PLUGINS`, `HAVE_BISON`, `HAVE_FLEX`), generates `common/version.i`, wires convenience libs into `libbabeltrace2`, and defines plugin/module link flags and dependencies.
- Risks/study notes: this file is the build graph backbone. Important integration points are generated metadata parser artifacts, built-in-vs-shared plugin dual builds, and platform-specific additions (`-lws2_32`, MinGW extra libs). There is one suspicious path inconsistency in the flex cleanup comment/rule area (`plugins/ctf/src/common/...` vs `plugins/ctf/common/src/...`) worth verifying in the real tree.
