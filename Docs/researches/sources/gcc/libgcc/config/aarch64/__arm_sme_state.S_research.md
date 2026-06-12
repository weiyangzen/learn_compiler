# Research: sources/gcc/libgcc/config/aarch64/__arm_sme_state.S

## Purpose
This routine reports a compact snapshot of SME state for callers that need to know whether SME is present and what the current `SVCR`/`TPIDR2_EL0` state is.

## Important APIs/Data Structures
The main API is `__arm_sme_state`, returning state bits in `x0` and `TPIDR2_EL0` in `x1`. It reads the hidden global `__aarch64_have_sme`.

## Control Flow
The routine first loads `__aarch64_have_sme`; when zero it returns `(0,0)`. Otherwise it reads `SVCR` and `TPIDR2_EL0`, masks the bottom two `SVCR` bits into `x0`, sets the top two bits of `x0` to advertise SME and TPIDR2 availability, and returns.

## Dependencies
It depends on `aarch64-asm.h` and on `__aarch64_have_sme` being initialized correctly by `__aarch64_have_sme.c`.

## Integration Points
This file is part of the SME helper set alongside save/restore/disable routines and provides state that higher layers can query without embedding privileged-register logic themselves.

## Risks
The bit-packing contract is implicit in the assembly comments, so callers must know how to decode `x0`. Any mismatch in that convention would silently corrupt feature interpretation.

## Test/Build Signals
Successful assembly and hidden-symbol resolution are the build signals. Runtime checks should verify `(0,0)` on non-SME systems and valid `SVCR` low bits plus a real `TPIDR2_EL0` value on SME-capable hardware.
