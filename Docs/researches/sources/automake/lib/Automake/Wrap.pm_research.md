# Research: sources/automake/lib/Automake/Wrap.pm

## Purpose
Formats word lists into wrapped paragraphs without depending on `Text::Wrap`, avoiding historical Perl behavior where oversized words could abort wrapping.

## Important APIs/Data Structures
Exports `wrap` and `makefile_wrap` on request. `_tab_length` is an internal helper that counts tabs as eight columns for accurate wrapping decisions.

## Control Flow
`wrap` starts with a header string, then iterates through values and decides whether each token fits on the current line once the end-of-line marker and spacing are considered. If not, it emits the configured continuation marker plus filler indentation. `makefile_wrap` specializes that logic for Makefiles with ` \` continuations and a hardcoded 72-column width.

## Dependencies
Uses only `Exporter` in this subset.

## Integration Points
`Automake::Variable` imports `makefile_wrap` to produce pretty and sorted variable definitions. Because Makefile line wrapping affects parser portability, this helper is part of Automake’s output-generation core.

## Risks
The implementation assumes whitespace tokenization by callers; it does not parse shell quoting or preserve embedded spacing. The hardcoded 72-column limit is policy embedded in code, so any future formatting change must update callers’ expectations.

## Test/Build Signals
The POD examples show intended use for both variable assignments and dependency lines. Inclusion in `sources/automake/lib/Automake/local.mk` confirms it is shipped as shared formatting infrastructure.
