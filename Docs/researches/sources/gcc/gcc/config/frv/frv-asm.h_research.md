# Research: sources/gcc/gcc/config/frv/frv-asm.h

## Purpose
Provides preprocessor helpers for FR-V assembly sources, abstracting VLIW `.p` opcode suffixing and optional underscore-prefixed external symbol names.

## Important APIs/Data Structures
- `P(A)` emits `A.p` when `__FRV_VLIW__` is enabled, else `A`.
- `P2(A)` emits `.p` only for FR500-and-above VLIW configurations.
- `EXT(NAME)` prepends `_` when `__FRV_UNDERSCORE__` is defined.

## Control Flow
The file is compile-time macro logic:
1. Assembly/C preprocessor evaluates FR-V configuration macros.
2. Source code uses `P`, `P2`, and `EXT` to expand into target-specific mnemonic or symbol spellings.

## Dependencies
- Depends on external defines `__FRV_VLIW__`, `__FRV_UNDERSCORE__`, and `__STDC__`.
- Intended for assembler support code rather than the C++ backend.

## Integration Points
- Shared by FR-V runtime/assembly sources that need portable opcode and symbol naming across FR-V variants.

## Risks
- Very small, but macro misuse can silently produce wrong mnemonics or symbol names in assembly.
- The `__STDC__` token-pasting branches reflect portability to older preprocessors and are easy to forget when modernizing.

## Test/Build Signals
- Validation comes from assembling FR-V support code across VLIW and underscore/no-underscore configurations.
- Preprocessor output inspection is sufficient for most regressions.
