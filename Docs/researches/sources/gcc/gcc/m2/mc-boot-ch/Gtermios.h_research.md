# Research: sources/gcc/gcc/m2/mc-boot-ch/Gtermios.h
## Purpose
This header defines the public Modula-2 termios ABI: an opaque handle type plus stable enums and function declarations for terminal control.

## Important APIs/Data Structures
`termios_TERMIOS` is an opaque `void *`. `termios_ControlChar` enumerates symbolic control-character slots, and `termios_Flag` enumerates input/output/control/local flags and baud-rate selectors. The header declares all lifetime, speed, attribute, flow-control, flag, and control-character functions implemented in `Gtermios.cc`.

## Control Flow
There is no runtime flow in the header. Its job is to freeze the enum namespace and provide declarations wrapped in `extern "C"`.

## Dependencies
It includes `config.h`, `system.h`, `stdbool.h`, the common `PROC` typedef block, and `GSYSTEM.h`.

## Integration Points
This header is the contract that generated Modula-2 code compiles against. `Gtermios.cc` interprets these enums and maps them to host termios constants.

## Risks
The enum space is intentionally broader than what some hosts support, so successful compilation does not guarantee every enum value will work at runtime. Public names such as `termios_b240400` preserve generator spelling even though the implementation maps that slot to `B230400`.

## Test/Build Signals
The large declaration set and opaque-handle approach signal that this is intended as a stable ABI header. There are no inline validation macros or compile-time compatibility checks.
