# Research: sources/cmake/Source/cmQTWrapUICommand.h

- Purpose: Declares the legacy Qt `qt_wrap_ui` command entry point.
- Important APIs/data structures: Exposes `cmQTWrapUICommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Control flow: The implementation generates headers, source files, and `moc` outputs from `.ui` inputs and updates caller-provided header/source list variables.
- Dependencies: Forward-declares `cmExecutionStatus`.
- Integration points: Used by older Qt integration workflows.
- Risks: Like `qt_wrap_cpp`, this is legacy compatibility code with naming and path behavior that existing projects may rely on exactly.
- Test/build signals: Tests should validate the generated triplet of files, variable updates, and exclusion behavior.
