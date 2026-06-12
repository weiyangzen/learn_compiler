# Research: sources/gcc/contrib/unicode/emoji-data.txt

## Purpose
This is a vendored Unicode Consortium data file for UTS #51 emoji properties. In this subset it primarily acts as upstream input for GCC's Unicode table generators, especially `gen_libstdcxx_unicode_data.py`, which extracts `Extended_Pictographic` ranges for libstdc++ grapheme and width-related logic.

## Important APIs/data structures
The file is line-oriented data rather than executable code. Its effective API is the `<codepoint or range> ; <property> # ...` record format, with major property blocks such as `Emoji`, `Emoji_Presentation`, `Emoji_Modifier`, `Emoji_Component`, and `Extended_Pictographic`. The file header identifies Unicode Emoji version 17.0 and the footer states `# Total elements: 2848`.

## Control flow
There is no internal control flow. Consumers stream the file, strip trailing comments, regex-match property-bearing lines, and expand single code points or `A..B` ranges into internal tables. In this subset, `gen_libstdcxx_unicode_data.py` ignores most sections and only treats `Extended_Pictographic` lines as a boolean table.

## Dependencies
Its dependencies are external governance and format stability from Unicode. In-repo dependencies are the scripts that parse it with regular expressions instead of a dedicated parser, so whitespace and comment conventions matter to downstream tooling.

## Integration points
`sources/gcc/contrib/unicode/gen_libstdcxx_unicode_data.py` reads this file directly and emits `__xpicto_edges` for libstdc++ Unicode support. The file also documents license routing via Unicode terms of use and complements `unicode-license.txt`, which carries the local copy of redistribution terms.

## Risks
Downstream scripts assume a narrow subset of the format and will silently ignore properties they do not know about. If Unicode changes spacing, field ordering, or semantics, GCC's regex-based consumers can under-parse data without a hard failure. The current generators also include reserved ranges when present in the source data, which can be surprising if a consumer expects only assigned characters.

## Test/build signals
The strongest build signal is that generators consuming this file produce deterministic tables and version-stamped output. The file header date (`2025-07-25`) and version (`17.0`) are concrete provenance markers; if generated libstdc++ headers change unexpectedly after replacing this file, this file is one of the first inputs to diff.
