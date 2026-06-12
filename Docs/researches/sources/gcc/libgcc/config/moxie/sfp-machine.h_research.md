# Research: sources/gcc/libgcc/config/moxie/sfp-machine.h

## Purpose
This header specializes libgcc's generic soft-float engine for the Moxie target. It establishes word size, multiplication and division strategies, endianness, NaN policy, and the comparison return type.

## Important APIs/Data Structures
The important surface is macro configuration rather than functions; representative definitions include _FP_W_TYPE_SIZE, _FP_W_TYPE, _FP_WS_TYPE, _FP_I_TYPE, CMPtype, _FP_MUL_MEAT_S, and 20 more. The header also declares `CMPtype` and a target-specific `_FP_CHOOSENAN` policy.

## Control Flow
There is no normal runtime control flow here. The header controls how generic soft-fp source files are compiled for Moxie.

## Dependencies
It depends on the surrounding soft-fp framework understanding the standard `_FP_*` machine hooks and on Moxie's big-endian assumptions remaining correct.

## Integration Points
Every Moxie soft-float helper generated from shared templates is indirectly shaped by this file.

## Risks
The comments themselves note uncertainty around some policies, especially NaN selection and tininess handling. That means numerical edge-case behavior deserves extra scrutiny.

## Test/Build Signals
The main build signal is successful integration into the Moxie runtime startup objects. Runtime checks are lightweight: startup must enter and leave `.init` and `.fini` correctly, and soft-float code must match the compiler ABI.
