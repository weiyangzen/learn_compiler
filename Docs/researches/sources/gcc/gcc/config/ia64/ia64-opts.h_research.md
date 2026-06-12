# Research: sources/gcc/gcc/config/ia64/ia64-opts.h

## Purpose
This header defines the IA-64 processor-selection enum used by option handling and scheduling decisions.

## Important APIs/Data Structures
- The central data structure is `enum processor_type` with `PROCESSOR_ITANIUM`, `PROCESSOR_ITANIUM2`, and sentinel `PROCESSOR_max`.
- The comment establishes a cross-file contract: the CPU attribute list in `ia64.md` must mirror this enum.

## Control Flow
There is no runtime behavior in the header. Its role is to provide a stable enumeration for command-line option decoding and later backend decisions.

## Dependencies
It depends on option-processing code and machine-description files using the same ordering and membership. The explicit mirror requirement with `ia64.md` is the critical dependency.

## Integration Points
Any code that interprets `-mtune=` or otherwise picks an IA-64 processor model relies on this enum. Scheduler models and CPU attributes consume it downstream.

## Risks
The risk is almost entirely synchronization drift: adding, removing, or reordering enum values without corresponding `ia64.md` and option-table updates creates subtle backend misselection bugs.

## Test/Build Signals
Build signals come from option parsing and machine-description consumers. Enumeration drift usually appears as compile-time mismatches or incorrect scheduling selection rather than local header failures.
