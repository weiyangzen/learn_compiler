# Research: sources/cmake/Source/cmProjectCommand.h

- Purpose: Declares the `project()` command entry point.
- Important APIs/data structures: Exposes the single function `cmProjectCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Control flow: The header is only the dispatch signature; the implementation parses project metadata, sets variables, enables languages, and runs configured include hooks.
- Dependencies: Forward-declares `cmExecutionStatus` and uses standard strings/vectors.
- Integration points: Registered in the command table so `project(...)` in `CMakeLists.txt` reaches the implementation.
- Risks: Semantic complexity is entirely hidden behind a minimal interface, which makes regressions hard to spot without command-level tests.
- Test/build signals: Coverage belongs at the command/integration level for variable setting, policies, include hooks, and language-enable behavior.
