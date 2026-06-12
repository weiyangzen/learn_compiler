# Research: sources/cmake/Source/cmQTWrapCPPCommand.cxx

- Purpose: Implements the legacy Qt C++ wrapping command by generating `moc` custom commands for input headers.
- Important APIs/data structures: Uses `cmMakefile`, `cmSourceFile`, `cmCustomCommand`, `cmCustomCommandLines`, and the `QT_MOC_EXECUTABLE` definition; tags generated sources as `QtWrapCppSource`.
- Control flow: The command validates argument count, reads the destination source-list variable, iterates each input file after the first two arguments, skips files with `WRAP_EXCLUDE`, computes a `moc_<basename>.cxx` output in the current binary directory, mirrors the `ABSTRACT` property from the source if present, resolves the header path from source or binary dir depending on whether it is generated, creates a custom command invoking `moc -o <out> <header>`, and appends the generated source to the named variable.
- Dependencies: Relies on `cmMakefile`, `cmSystemTools`, `cmRange`, and custom-command infrastructure.
- Integration points: Supports older `FindQt`-style projects that still use explicit wrap commands rather than AUTOMOC.
- Risks: Output naming is basename-based and can collide for different headers with the same stem; behavior also depends on `QT_MOC_EXECUTABLE` and on source/generated-file metadata being set correctly.
- Test/build signals: Tests should cover `WRAP_EXCLUDE`, generated-versus-source header resolution, abstract property propagation, and custom-command dependency/output wiring.
