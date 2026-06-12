# Research: sources/gcc/gcc/m2/gm2-compiler/M2Const.def

## Purpose
This module publishes the frontend's coarse constant-kind classification enum.

## Important APIs/Data Structures
Its only exported item is `constType`, an enumeration with values `unknown`, `set`, `str`, `constructor`, `array`, `cast`, `boolean`, `ztype`, `rtype`, `ctype`, `procedure`, and `char`.

## Control Flow
There is no procedural API. The enum is consumed by other modules as a compact tag describing what kind of constant a symbol or compile-time value represents.

## Dependencies
The module has no explicit imports or state.

## Integration Points
It is a shared vocabulary between constant resolution, ALU/value handling, declaration code, and any semantic checks that need to distinguish scalar, aggregate, or procedure-valued constants.

## Risks
Because the enum is small and central, adding or reordering values has wide compatibility impact. The naming also implies a layered type system where callers must distinguish these coarse constant kinds from full symbol types.

## Test/Build Signals
Build signals are mostly compile-time agreement on the enum definition. Behavioral validation depends on downstream modules consistently mapping symbols and values to the right `constType`.
