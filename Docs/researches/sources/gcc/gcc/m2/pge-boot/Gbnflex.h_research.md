# Research: sources/gcc/gcc/m2/pge-boot/Gbnflex.h

## Purpose
This header defines the public lexer API and token enumeration for the bootstrap `bnflex` scanner. It is the contract consumed by parser-like code that wants symbolic token access instead of raw characters.

## Important APIs/Data Structures
The central type is the `bnflex_TokenType` enum, which includes identifiers, literals, punctuation markers, grammar keywords, epsilon, and EOF. The API exports source control, character get/put, token comparison and retrieval, whitespace skipping, token advancement, reserved-word checks, and debug toggling.

## Control Flow
Typical use is open a source, call `bnflex_AdvanceToken` to populate current-token state, test it with `IsSym` or `SymIs`, and eventually close the source. Character-level functions and token pushback support lower-level or recovery-oriented parsing flows.

## Dependencies
The header depends on `GNameKey.h` and `stdbool.h`, plus standard gm2 linkage macros. It does not expose the reserved-word table or file-handle details used internally.

## Integration Points
The enum values align with the reserved-word table seeded in `Gbnflex.cc`. Any parser using this header implicitly depends on that implementation’s tokenization rules and the `NameKey` interning layer.

## Risks
The enum is large and order-dependent, so any mismatch between generated code and the implementation’s reserved-word mapping will be severe. The header also does not advertise fixed token buffer limits or the quote/comment state machine embodied by the implementation.

## Test/Build Signals
ABI stability of the enum and function signatures is critical. Runtime tests should verify each token family, especially punctuation and reserved words whose classifications are seeded manually in the implementation.
