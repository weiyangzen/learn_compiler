# Research: sources/gcc/gcc/testsuite/gcc.target/avr/mmcu/tiny-caller-save.c

## Purpose
This file is a MCU-specific compile test under GCC's AVR target testsuite. The executable logic centers on __udivmoddi4.

## Important APIs/Data Structures
`__udivmoddi4(UDItype n, UDItype d)`: returns/operates as `UDItype` and is part of the test surface.
Typedefs present: `typedef int SItype __attribute__ ((mode (SI)))`; `typedef unsigned int USItype __attribute__ ((mode (SI)))`; `typedef int DItype __attribute__ ((mode (DI)))`; `typedef unsigned int UDItype __attribute__ ((mode (DI)))`; `typedef union`.
Structured types present: `struct DWstruct`; `union (anonymous)`.

## Control Flow
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Harness options constrain the compile: `"-mmcu=avrtiny -gdwarf -Os"`.

## Integration Points
This test integrates with the AVR multilib/device configuration layer through `-mmcu=...`, so backend feature selection is part of the contract.

## Risks
Primary risks: device-specific expectations may diverge when AVR feature tables or default library sequences change.

## Test/Build Signals
Harness configuration: mode=`compile`. options=`"-mmcu=avrtiny -gdwarf -Os"`.
