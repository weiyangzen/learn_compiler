# Research: sources/gcc/gcc/opt-include.awk

## Purpose
Extracts `HeaderInclude` and `SourceInclude` directives from normalized option records and emits Makefile-style variables describing extra generated include dependencies.

## Important APIs/data structures
- State flags `h_next` and `c_next` determine whether the next input line should be treated as a header or source include path.
- Emits `OPTIONS_H_EXTRA += $(srcdir)/...` and `OPTIONS_C_EXTRA += $(srcdir)/...`.

## Control flow
`BEGIN` clears the pending-state flags. When it sees a `HeaderInclude` record key, it sets `h_next`; `SourceInclude` sets `c_next`. The very next record line is emitted into the corresponding Makefile variable and the flag is cleared. There is no extra parsing beyond this two-line directive/value protocol.

## Dependencies
- Consumes the flattened option-record stream produced by upstream scripts.
- Assumes directive/value pairs appear in the expected order, one value immediately after each directive.

## Integration points
This script sits between option metadata and the build system, allowing `.opt` files to request extra headers or source includes that must be fed into option code generation.

## Risks
- Extremely stateful and minimal parsing: missing or reordered value lines silently produce wrong output.
- No validation of duplicated paths or malformed records.

## Test/build signals
Success is visible in generated make variables and, indirectly, whether option-generation compilation can find all needed headers/sources. There are no embedded tests.
