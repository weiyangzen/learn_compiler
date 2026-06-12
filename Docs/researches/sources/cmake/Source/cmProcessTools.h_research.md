# Research: sources/cmake/Source/cmProcessTools.h

- Purpose: Declares helper abstractions for running subprocesses and incrementally parsing their output.
- Important APIs/data structures: Nested `OutputParser` interface, `LineParser` convenience base with logging support, `OutputLogger`, and static `RunProcess`; `Encoding` aliases `cmProcessOutput::Encoding`.
- Control flow: Clients subclass `OutputParser` or `LineParser`, hand parser instances to `RunProcess`, and receive callbacks as stdout/stderr chunks or completed lines arrive.
- Dependencies: Depends on `cmProcessOutput` and `cmUVProcessChain`.
- Integration points: Reused by CMake subsystems that launch tools and want structured consumption of output rather than ad hoc polling.
- Risks: `OutputParser::Process` returns a continue/stop signal, so parser implementations must be careful not to stop too early; line parsing semantics are separator-driven and may not suit binary-ish tools.
- Test/build signals: Tests should validate parser shutdown behavior, CR handling, custom separators, and combined stdout/stderr process execution.
