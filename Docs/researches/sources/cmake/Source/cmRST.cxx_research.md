# Research: sources/cmake/Source/cmRST.cxx

## Purpose
Implements `cmRST`, a lightweight reStructuredText and Sphinx subset processor used to print CMake command-line help and to inline `.rst` fragments from module files.

## Important APIs/data structures
`cmRST::ProcessFile` is the public entry point. Internal state is carried by `MarkupType`, `DirectiveType`, `IncludeDepth`, `MarkupLines`, the replacement map/set, and a large set of precompiled `cmsys::RegularExpression` objects for directives, roles, links, substitutions, and module markers.

## Control flow
`ProcessFile` opens a file, records its directory, and routes to `ProcessRST` or `ProcessModule`. `ProcessRST` streams lines through `ProcessLine`, which acts as a state machine for explicit markup, literal blocks, `include`, `toctree`, and replacement directives. `Reset` finalizes the pending directive block, `OutputLine` performs inline role/link/literal rewriting, and `ProcessInclude` recursively instantiates another `cmRST` to process included content with include-depth protection.

## Dependencies
Relies on `cmsys::ifstream` and `cmsys::RegularExpression` for I/O and pattern matching, `cmSystemTools` for file/path and line reading, `cmAlgorithms`/`cmRange` for range helpers, `cmStringAlgorithms` for concatenation/joining, and `cmVersion` for the built-in `|release|` substitution.

## Integration points
Consumes `.rst` help files and CMake module comment blocks, preserves replacement state across normal includes, and emits final formatted help text to the output stream supplied at construction.

## Risks
Behavior is intentionally only a subset of full RST/Sphinx, so unsupported directives silently fall back to plain output. The parser is heavily stateful, making newline handling, indentation trimming, and nested includes sensitive to small changes. Recursive includes are capped at depth 10, which prevents runaway recursion but can truncate unusually deep include graphs.

## Test/build signals
The file header explicitly says behavior changes must be reflected in `Help/manual/cmake-developer.7.rst` and `Tests/CMakeLib/testRST.(rst|expect)`, which is the strongest local signal for expected verification coverage.
