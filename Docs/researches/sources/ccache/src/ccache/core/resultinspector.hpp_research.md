# Research: sources/ccache/src/ccache/core/resultinspector.hpp
## Purpose
Declares the result-inspection visitor used to render result cache-entry metadata as text.

## Important APIs/Data Structures
- `class ResultInspector : public result::Deserializer::Visitor`
- Constructor accepts a destination `FILE*`.
- Overrides header, embedded-file, and raw-file callbacks.

## Control Flow
- The header defines a stateless streaming visitor interface around an owned output stream pointer.

## Dependencies
- Depends on `result.hpp`, `FILE*`, spans, and fixed-width integers.

## Integration Points
- Paired with `result::Deserializer` and CLI inspection code.

## Risks
- Because it is only a visitor declaration, correctness depends almost entirely on the deserializer driving it with valid metadata.

## Test/Build Signals
- Narrow interface and no inline logic keep compilation risk low; output formatting changes live in the `.cpp`.
