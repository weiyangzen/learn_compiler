# Research: sources/gcc/gcc/common/config/lm32/lm32-common.cc

## Purpose
This file provides the Lattice Mico32 backend's common-hook instantiation with SJLJ exception handling forced on.

## Important APIs/Data Structures
Its important customization is `TARGET_EXCEPT_UNWIND_INFO sjlj_except_unwind_info`, followed by the exported `targetm_common`.

## Control Flow
There is no local executable logic beyond selecting the shared SJLJ unwind hook.

## Dependencies
It depends on the common hook layer and the default SJLJ helper from `common-targhooks.cc`.

## Integration Points
LM32 inherits all other common defaults while pinning its unwind policy through the hook table.

## Risks
Any future LM32 unwind-mechanism change would need to update this file; otherwise exception behavior remains locked to SJLJ.

## Test/Build Signals
The relevant signal is correct exception-unwind selection in LM32-targeted builds.
