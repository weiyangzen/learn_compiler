# Research: sources/cmake/Source/CPack/WiX/cmWIXRichTextFormatWriter.h

## Purpose
Declares the helper that writes RTF documents from plain text for WiX assets.

## Important APIs/Data Structures
- Public API is intentionally tiny: construct with a filename, call `AddText()`, let destruction finalize.
- Private helpers cover RTF scaffolding and Unicode emission.

## Control Flow
The object is stream-oriented and RAII-based, with document start/end tied to construction/destruction.

## Dependencies
Depends on `cmsys::ofstream` and basic string support.

## Integration Points
Used by WiX license generation to synthesize `.rtf` from `.txt`.

## Risks
Because finalization happens in the destructor, partial writes or exception-like early exits could leave malformed files if the lifecycle is interrupted unexpectedly.

## Test/Build Signals
Compile-time signal is small; runtime validation should focus on produced RTF structure and encoding behavior.
