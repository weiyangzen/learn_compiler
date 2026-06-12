# Research: sources/gcc/gcc/m2/mc-boot/GmcPretty.cc

## Purpose
`GmcPretty.cc` implements a lightweight pretty-print state machine for code generation. It tracks indentation, pending spaces, cursor position, output line count, and a stack of temporary formatting contexts while delegating actual character emission to caller-supplied callbacks.

## Important APIs/Data Structures
- `mcPretty__T1_r` stores callbacks, spacing flags, seek/current positions, indentation level, and an optional stacked predecessor.
- Public API: `mcPretty_initPretty`, `mcPretty_dupPretty`, `mcPretty_killPretty`, `mcPretty_pushPretty`, `mcPretty_popPretty`, getters/setters, `mcPretty_print`, `mcPretty_prints`, and `mcPretty_raw`.
- Internal helpers `flushSpace` and `flushIndent` enforce delayed whitespace behavior.

## Control Flow
`mcPretty_initPretty` allocates a state object with zeroed counters. `print` wraps a C array into a `DynamicStrings_String`; `prints` scans the string, treating the two-character sequence `\\n` as a logical newline that resets `curPos`, increments `curLine`, and defers indentation on the next token. `raw` emits characters verbatim. `pushPretty` clones the current state and chains it via `stacked`; `popPretty` copies mutable position flags back to the previous frame and discards the clone.

## Dependencies
The implementation uses `GDynamicStrings` for string wrapping and `GStorage` for heap allocation. The actual sink is abstracted through function pointers supplied by callers.

## Integration Points
This module is intended for code generators that need layout control without embedding file I/O directly. Because it reports cursor and seek positions, other emitters can make formatting decisions based on current output width or line state.

## Risks
`mcPretty_killPretty` returns immediately after setting the pointer to null, leaving the `Storage_DEALLOCATE` path unreachable and leaking every allocated pretty object. `prints` interprets escaped `\\n` pairs rather than literal newline characters, so callers must know the encoding convention. The object is mutable and not thread-safe, and `popPretty` assumes the stacked parent is non-null.

## Test/Build Signals
The file is generated and exposes `_M2_mcPretty_init/_fini`, though they are no-ops. There are no local tests; useful signals would be output snapshots covering indentation, `setNeedSpace`/`noSpace`, nested `pushPretty`/`popPretty`, and literal-vs-escaped newline handling.
