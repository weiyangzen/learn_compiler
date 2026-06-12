# Research: sources/gcc/gcc/config/avr/avr-modes.def

## Purpose
This file declares AVR-specific extra machine modes. It adds a 24-bit integer/fractional mode pair, specialized condition-code modes, and shrinks fixed-point accumulator modes to 64 bits to keep them practical on an 8-bit target.

## Important APIs/data structures
- `FRACTIONAL_INT_MODE (PSI, 24, 3);`
- `INT_N (PSI, 24);`
- `CC_MODE (CCN);`
- `CC_MODE (CCZN);`
- `ADJUST_BYTESIZE`, `ADJUST_ALIGNMENT`, `ADJUST_IBIT`, `ADJUST_FBIT` for `TA` and `UTA`

## Control flow
There is no runtime control flow. The file is consumed by GCC’s machine-mode generation machinery:
- defines PSI as a 24-bit fractional/integer mode
- adds AVR-specific condition-code modes keyed to SREG flags
- rewrites TA/UTA mode properties to 64-bit sized accumulators with AVR-specific bit layout

## Dependencies
- Depends on GCC mode-generation infrastructure and macros provided by the includer.
- The comment says the TA/UTA changes require special treatment in `avr.cc` and `avr-lib.h`.

## Integration points
- Feeds generated machine-mode definitions used throughout the AVR backend.
- Supports fixed-point builtins and condition handling referenced by `avr-c.cc`.

## Risks
- Machine-mode definition changes have deep backend consequences.
- The comment explicitly warns that TA/UTA need special handling elsewhere, so this file must stay synchronized with those consumers.

## Test/build signals
- Backend compilation is the first check that the mode definitions remain coherent.
- Fixed-point and condition-code tests are the practical validation for PSI, CCN, CCZN, TA, and UTA behavior.
