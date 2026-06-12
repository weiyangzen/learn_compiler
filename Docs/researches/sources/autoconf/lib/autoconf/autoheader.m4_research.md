# Research: sources/autoconf/lib/autoconf/autoheader.m4

## Purpose
`autoheader.m4` defines the trace-only interface through which configure macros describe C preprocessor templates and verbatim text for `autoheader` to assemble into `config.h.in`.

## Important APIs/Data Structures
Main macros are `AH_OUTPUT`, `AH_VERBATIM`, `AH_TEMPLATE`, `AH_TOP`, `AH_BOTTOM`, and the counter `_AH_COUNTER`. `AH_OUTPUT` itself expands to nothing during normal macro expansion and exists to be read via `autoconf --trace`.

## Control Flow
`AH_VERBATIM` conditionally emits trace metadata only for literal keys, protecting against indirection. `AH_TEMPLATE` wraps a description into a comment block and appends `#undef KEY`. `AH_TOP` and `AH_BOTTOM` increment `_AH_COUNTER` and create specially sorted synthetic keys so `autoheader` can place verbatim text at the top or bottom of generated headers.

## Dependencies
It depends on M4sugar helpers such as `AS_LITERAL_WORD_IF`, `AS_ESCAPE`, `m4_text_wrap`, `m4_incr`, and `_m4_expand`. The consumer is `autoheader`, not normal shell code emitted by `configure`.

## Integration Points
Feature-test macros like those in `c.m4` can call `AH_VERBATIM` or `AH_TEMPLATE` to register header content. `autoheader` then traces these macros to build `config.h.in`, while `autoconf` itself sees no direct output from them.

## Risks
Because the interface is trace-driven and silent during ordinary expansion, it is easy to assume a macro is unused when its only effect is for `autoheader`. Ordering of `AH_TOP` and `AH_BOTTOM` relies on synthetic sortable keys, so changing key conventions would affect header layout.

## Test/Build Signals
The visible signal is generated `config.h.in` content: comment-wrapped templates, top/bottom verbatim blocks, and stable ordering through `_AH_COUNTER`. Absence of literal keys suppresses output by design.
