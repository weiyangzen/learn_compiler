# Research: sources/cmake/Source/cmQTWrapCPPCommand.h

- Purpose: Declares the legacy Qt `qt_wrap_cpp` command entry point.
- Important APIs/data structures: Exposes `cmQTWrapCPPCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Control flow: The header is only the command contract; the implementation discovers input headers, generates `moc_*.cxx` custom commands, and appends them to a source-list variable.
- Dependencies: Forward-declares `cmExecutionStatus`.
- Integration points: Wired into command registration for older Qt wrapping workflows.
- Risks: Legacy command surface means compatibility expectations are high even if modern Qt autogen paths are preferred elsewhere.
- Test/build signals: Command-level tests should validate generated source naming, exclusion behavior, and source-list variable updates.
