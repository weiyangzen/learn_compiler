# Research: sources/gcc/libgcc/config/fr30/lib1funcs.S

## Purpose
This file implements core FR30 `libgcc` arithmetic helpers in assembly: signed/unsigned division and modulo plus simple unary integer operations.

## Important APIs/Data Structures
- Exports `__udivsi3`, `__divsi3`, `__umodsi3`, `__modsi3`, `__negsi2`, and `__one_cmplsi2`.
- Uses macros `FUNC_START`, `FUNC_END`, and recursive macro `DIV_BODY`.

## Control Flow
- Division and modulo helpers load the dividend into the FR30 `mdl` register, execute `div0u`/`div0s` followed by 32 `div1` steps, then finish with signed-fixup instructions for the signed variants.
- Quotient helpers return `mdl`; remainder helpers return `mdh`.
- Unary helpers are trivial subtract/XOR sequences.

## Dependencies
- Depends on FR30 hardware divide support and assembler macros.

## Integration Points
- Satisfies compiler-emitted helper calls for integer arithmetic on FR30.

## Risks
- Comments note that overflow is not handled explicitly, so semantics depend on the target's expected helper contract.
- Recursive macro expansion is compact but less obvious to readers unfamiliar with FR30 division instructions.

## Test/Build Signals
- Arithmetic regression tests for divide/modulo and unary ops are the practical validation.
