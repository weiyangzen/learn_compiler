# Research: sources/gcc/contrib/filter_knr2ansi.pl

## Purpose
`filter_knr2ansi.pl` rewrites K&R-style C function declarations from standard input into ANSI-style prototypes by merging the following argument declaration lines into the function signature.

## Important APIs/Data Structures
The entire input is stored in `@blah`, allowing in-place rewriting. The script tracks indices such as `$funci`, `$lastline`, and `$i` while it scans for lines that look like K&R function headers and then splices declaration text into the header line.

## Control Flow
The first loop searches for a line matching a simplistic function-header regex. When found, it rewrites the header to `name (`, advances until the opening brace, converts intermediate semicolons to commas except on the last declaration line, clears the original declaration lines, appends the collected argument declarations into the header, and terminates the rewritten signature with `)
`. A second loop prints the transformed buffer.

## Dependencies
There are no module imports or external tool dependencies beyond Perl itself. Input and output are entirely stream-based.

## Integration Points
This is a one-off source filter that could be used in old-code migration or documentation preprocessing where ANSI signatures are easier to parse. It is not tightly coupled to other listed GCC tooling.

## Risks
The regex is intentionally naive and will mis-handle complex declarations, multi-line headers, return types with punctuation, or prototypes that only superficially resemble K&R form. The whole-file buffering approach is simple but not scalable for very large inputs.

## Test/Build Signals
No tests are provided. The only behavioral signal is whether transformed output retains valid C syntax for the specific K&R patterns the script expects.
