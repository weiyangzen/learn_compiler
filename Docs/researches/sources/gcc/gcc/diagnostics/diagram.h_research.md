# Research: sources/gcc/gcc/diagnostics/diagram.h

## Purpose
Introduces the lightweight wrapper used when diagnostics want to attach text-art diagrams plus human-readable fallback text.

## Important APIs/Data Structures
`diagnostics::diagram` stores a `const text_art::canvas &` and a non-null `const char *` alternative-text string. Accessors are `get_canvas()` and `get_alt_text()`.

## Control Flow
Producers construct a `diagram` around an already-built canvas and pass it to `context::emit_diagram`. Sinks then decide whether to render the canvas, the alt text, or both depending on output capabilities.

## Dependencies
Depends on forward-declared `text_art::canvas` and on `gcc_assert` for the alt-text non-null precondition.

## Integration Points
`diagnostics::context` owns the diagram theme selection and forwards diagrams to sinks. This header is the bridge between diagram-producing analyses and sink-specific renderers.

## Risks
The type borrows both the canvas and the alt-text pointer, so producer lifetime must exceed sink consumption. There is also no ownership or copy semantics here, by design.

## Test/Build Signals
No local tests. Correctness is mostly structural, while behavioral testing likely lives in sink and text-art integration code.
