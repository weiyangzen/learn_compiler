# Research: sources/gcc/gcc/config/msp430/msp430-c.cc

## Purpose
Provides MSP430 C front-end glue for target pragmas, specifically registration of MSP430 address spaces exposed through C keywords.

## Important APIs/data structures
- `msp430_register_pragmas()`: implementation of `REGISTER_TARGET_PRAGMAS`.
- Front-end API usage: `c_register_addr_space`.
- Address spaces referenced: `ADDR_SPACE_NEAR` and, conditionally, `ADDR_SPACE_FAR`.

## Control flow
- Always registers `__near` as an address-space keyword.
- Checks the global backend state `msp430x`; only when the extended ISA is enabled does it register `__far`.

## Dependencies
- Includes C-family support (`c-family/c-common.h`) and target declarations from `msp430-protos.h`.
- Depends on the global `msp430x` flag being initialized before pragma registration.

## Integration points
- Hooked from `REGISTER_TARGET_PRAGMAS()` in `msp430.h`.
- Bridges backend address-space support into the C front end’s type system and parsing rules.

## Risks
- `__far` availability depends on runtime target state, so source portability across `-mcpu`/`-mmcu` settings can change accepted syntax.
- The file is intentionally narrow; any additional language-facing MSP430 keywords must be added elsewhere.

## Test/build signals
- Front-end tests should confirm `__near` is always accepted.
- `__far` should be accepted only for MSP430X configurations and rejected or absent otherwise.
