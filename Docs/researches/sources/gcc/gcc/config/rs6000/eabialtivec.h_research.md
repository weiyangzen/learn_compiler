# Research: sources/gcc/gcc/config/rs6000/eabialtivec.h

## Purpose
This header extends the embedded EABI RS/6000 configuration to make AltiVec support part of the default target profile.

## Important APIs/Data Structures
- `TARGET_DEFAULT` becomes `OPTION_MASK_EABI | OPTION_MASK_ALTIVEC`.
- `ASM_DEFAULT_EXTRA` injects `-maltivec` for the assembler when VSX, explicit Altivec, or explicit `no-maltivec` flags have not already settled the choice.
- `SUBSUBTARGET_OVERRIDE_OPTIONS` sets `rs6000_altivec_abi = 1`, enabling the AltiVec ABI path.

## Control Flow
There is no algorithmic control flow, but the assembler spec fragment is conditional on other command-line options. If the user does not explicitly resolve vector ISA selection, the header biases the assembler toward AltiVec mode.

## Dependencies
- Base embedded EABI configuration.
- RS/6000 option state such as `rs6000_altivec_abi`.
- Driver/assembler spec machinery that consumes `ASM_DEFAULT_EXTRA`.

## Integration Points
This file is used by embedded PowerPC targets that want EABI plus vector support by default. It affects frontend predefined state indirectly through target options, assembler invocation, and backend ABI mode.

## Risks
- Forcing default AltiVec behavior can generate instructions unavailable on older embedded hardware if this fragment is selected too broadly.
- The implicit assembler flag logic must remain aligned with backend defaults, or frontend/backend ISA assumptions can diverge.

## Test/Build Signals
Signals include default AltiVec-enabled compilation without explicit `-maltivec`, correct assembler flag emission, and ABI-consistent handling of vector arguments and returns.
