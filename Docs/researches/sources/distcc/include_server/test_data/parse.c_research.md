# Research: sources/distcc/include_server/test_data/parse.c

## Purpose
Stresses the parser with unusual include spellings: `#includenext`, angle and quote forms, line continuations, comments inside directives, and trailing comments.

## Important APIs/Data Structures
- `#includenext "incnext.h"`
- `#include <angle.c>`
- `#include "quote.c"`
- Spliced directive that resolves to `"quote1.c"`
- `#include "foo.h" // in dfoo`

## Control Flow
The file is a sequence of include directives with increasingly awkward formatting intended to test lexing and directive normalization.

## Dependencies
Depends on external fixture files matching the named includes and on support for the nonstandard `includenext` token.

## Integration Points
This is a central parser-behavior fixture for the include server.

## Risks
Whitespace folding, backslash-newline handling, comment stripping, and nonstandard directive recognition are all easy failure points for ad hoc scanners.

## Test/Build Signals
A robust analyzer should recover all intended include targets, including the line-spliced `"quote1.c"` dependency.
