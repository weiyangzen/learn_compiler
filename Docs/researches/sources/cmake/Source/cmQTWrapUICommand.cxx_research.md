# Research: sources/cmake/Source/cmQTWrapUICommand.cxx

- Purpose: Implements the legacy UI wrapping command by generating `uic` and `moc` custom commands for each `.ui` file.
- Important APIs/data structures: Reads `QT_UIC_EXECUTABLE` and `QT_MOC_EXECUTABLE`, updates separate header/source list variables, and emits three `cmCustomCommand` objects per input for `<name>.h`, `<name>.cxx`, and `moc_<name>.cxx`.
- Control flow: After validating arity, the command iterates each UI file, skips `WRAP_EXCLUDE`, resolves the input path relative to source or binary dir, computes output names in the current binary directory, appends them to the caller-provided list variables, then creates custom commands for `uic -o <h>`, `uic -impl <h> -o <cxx>`, and `moc -o <moc> <h>` with the appropriate dependency chains.
- Dependencies: Uses `cmMakefile`, `cmSourceFile`, `cmCustomCommand`, and `cmSystemTools`.
- Integration points: Legacy Qt UI code generation path for projects not using AUTOUIC/AUTOMOC.
- Risks: Output basename collisions and dependence on executable definitions are the main operational hazards; the generated `.cxx` depends on the generated header, so incorrect dependency wiring would break incremental builds.
- Test/build signals: Important tests are source/header list accumulation, dependency ordering across the three commands, generated input path resolution, and exclusion handling.
