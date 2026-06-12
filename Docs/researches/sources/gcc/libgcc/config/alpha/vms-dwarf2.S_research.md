# Research: sources/gcc/libgcc/config/alpha/vms-dwarf2.S

## Purpose
This file forces VMS DWARF2 debug sections to be laid out sequentially so GDB can read them reliably.

## Important APIs/Data Structures
Its “APIs” are global section anchor symbols like `$dwarf2.debug_abbrev`, `$dwarf2.debug_info`, and `$dwarf2.debug_str` emitted into the corresponding VMS sections.

## Control Flow
There is no runtime logic. The file simply opens each debug section with `NOWRT`, aligns it, and emits a named symbol to force linker treatment.

## Dependencies
It depends on VMS section semantics and linker behavior.

## Integration Points
This is purely a link-layout aid for debug information, complementary to the separate EH section sequentializer in `vms-dwarf2eh.S`.

## Risks
Its usefulness is entirely toolchain-specific; if VMS linker or debugger behavior changes, the workaround may become obsolete or insufficient.

## Test/Build Signals
The signal is a linked VMS image whose DWARF debug sections are readable by GDB, with the expected anchor symbols present.
