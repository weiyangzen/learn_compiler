# Research: sources/gcc/gcc/config/mips/elforion.h

## Purpose
This header sets the default CPU string for the MIPS Orion configuration.

## Important APIs/Data Structures
- `MIPS_CPU_STRING_DEFAULT` is defined as `"orion"`.

## Control Flow
There is no procedural logic. Other target code consults the default CPU string when no explicit CPU option is supplied.

## Dependencies
- Consumed by the surrounding MIPS target configuration stack.

## Integration Points
- Feeds default `-march`/tuning selection for the Orion-oriented target configuration.

## Risks
- Small surface area, but the default CPU identity affects scheduling, ISA assumptions, and ABI defaults elsewhere.

## Test/Build Signals
Signals are correct default code-generation behavior when building the Orion configuration without explicit CPU options.
