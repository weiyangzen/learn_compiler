# Research: sources/cmake/Source/cmQtAutoGen.h

- Purpose: Declares shared helper types and utilities used across Qt autogen support code.
- Important APIs/data structures: `ConfigString`, `ConfigStrings<C>`, `IntegerVersion`, `CompilerFeatures`, enum `GenT`, constant `ParallelMax`, utility functions for naming/quoting/path manipulation, merge helpers `UicMergeOptions`/`RccMergeOptions`, and nested `RccLister`.
- Control flow: Consumers use the static helpers for formatting and option merging, and instantiate `RccLister` when they need to enumerate files referenced by `.qrc` resources.
- Dependencies: Uses strings, vectors, hash maps, shared pointers, and `cm::string_view`.
- Integration points: Shared infrastructure for AUTOMOC/AUTOUIC/AUTORCC implementations and related Qt generator utilities.
- Risks: The helpers encode Qt-version-sensitive command-line semantics and filename/path conventions; subtle changes can ripple across multiple autogen paths.
- Test/build signals: Tests should cover option merging rules, quoting, suffix/path helpers, and `RccLister` file enumeration from both tool output and manual fallback parsing.
