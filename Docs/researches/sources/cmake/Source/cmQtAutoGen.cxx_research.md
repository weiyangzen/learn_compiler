# Research: sources/cmake/Source/cmQtAutoGen.cxx

- Purpose: Implements common Qt autogen helper logic for option merging, command quoting, filename manipulation, and `.qrc` file enumeration.
- Important APIs/data structures: File-local `MergeOptions`, public static helpers such as `GeneratorName`, `Tools`, `Quoted`, `QuotedCommand`, `AppendFilenameSuffix`, `UicMergeOptions`, `RccMergeOptions`, and `RccLister::list`; local helpers `RccListParseContent` and `RccListParseOutput` parse qrc contents or `rcc` output.
- Control flow: Option merging walks new options, updates existing value-taking flags in place when appropriate, and appends otherwise new flags; `RccLister::list` checks the qrc file, prefers running the configured `rcc` list command in the qrc directory so output stays relative, parses stdout/stderr into file names or missing-file diagnostics, falls back to manual XML-like parsing when `rcc` is unavailable, then collapses all entries to absolute paths.
- Dependencies: Uses `cmSystemTools`, `cmProcessOutput`, `cmDuration`, `cmsys::RegularExpression`, and file I/O via `cmsys::ifstream`.
- Integration points: Supports higher-level Qt autogen generators and any code that needs stable quoting or qrc-resource dependency enumeration.
- Risks: The fallback qrc parser is regex/string based rather than XML-aware, so unusual formatting can be misread; `rcc` output parsing also assumes specific error text shapes.
- Test/build signals: Valuable tests include Qt4/Qt5-style option merging, quote escaping, qrc listing with an available `rcc`, fallback parsing from qrc content, handling of missing embedded files, and conversion of relative qrc entries to absolute paths.
