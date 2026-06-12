# Research: sources/gcc/gcc/config/visium/visium-modes.def

## Purpose
This mode-definition file adds Visium-specific condition-code modes used to distinguish which flag subsets are valid after different integer and floating-point operations.

## Important APIs/data structures
- `CC_MODE (CCNZ)`
- `CC_MODE (CCC)`
- `CC_MODE (CCV)`
- `CC_MODE (CCFP)`
- `CC_MODE (CCFPE)`

## Control flow
- The file is processed by GCC's mode generator, not compiled directly.
- Each `CC_MODE` declaration creates target-specific condition-code modes that backend compare and branch logic can request.
- The comments document the semantic partition:
  only N/Z valid,
  only carry-valid,
  only overflow-valid,
  and two floating-point comparison families depending on unordered-exception behavior.

## Dependencies
- Depends on GCC mode-generation infrastructure.
- Intended for consumption by Visium compare/branch selection logic declared in `visium-protos.h`.

## Integration points
- Supports backend helpers like `visium_select_cc_mode`, `visium_split_cbranch`, and `output_cbranch`.
- Must remain aligned with the condition-code semantics encoded in the Visium machine description.

## Risks
- Incorrect mode semantics can make branch folding or compare reuse unsound.
- Since the file feeds generated enums and metadata, breakage may appear later in the build rather than at the edit site.

## Test/build signals
- Mode-generation or backend compile failures are the first build signal.
- Behavioral validation should focus on integer and floating-point branch generation that depends on the distinct CC modes.
