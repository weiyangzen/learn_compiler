# Research: sources/cmake/Source/cmDocumentation.cxx

## Purpose
Implements CMake's command-line documentation system: parsing help/version switches, dispatching to manual or listing modes, reading `.rst` help files, and formatting placeholder output for deprecated help modes.

## Important APIs/Data Structures
- Constructor seeds standard option documentation.
- Main entry points: `CheckOptions`, `PrintRequestedDocumentation`, and `PrintDocumentation`.
- Many specialized printers: `PrintVersion`, `PrintVersionJson`, `PrintHelp*`, `PrintFiles`, `PrintNames`, `PrintOldCustomModules`.
- `RequestedHelpItem` stores `HelpType`, optional output filename, and argument.
- Uses `cmDocumentationFormatter`, `cmDocumentationSection`, and `cmRST`.

## Control Flow
`CheckOptions` scans argv for supported help/version options, sometimes consuming a keyword argument and optional output file, and records each requested action. `PrintRequestedDocumentation` iterates those requests, opening output files when specified and dispatching through `PrintDocumentation`. Manual and listing helpers glob `Help/*.rst` content, render it through `cmRST`, or print headings discovered in the files.

## Dependencies
Depends on filesystem globbing, regexes, JSON support when not bootstrapping, `cmRST`, `cmVersion`, `cmSystemTools`, and the documentation formatter/section types.

## Integration Points
This file is the front door for `cmake --help*` and `--version` behavior. It also bridges generated documentation sections from tools like CMake, CTest, and CPack with on-disk manual content under the Help tree.

## Risks
The option parser contains many legacy-compatibility branches and warnings for deprecated formats. Output correctness depends on file layout under `Help/`, filename-to-keyword normalization, and the exact behavior of `cmRST` processing.

## Test/Build Signals
This area is rich in integration-test signals: command-line option parsing, JSON version output, manual lookup, list ordering, deprecated-format warnings, and placeholder-file generation for removed help modes.
