# Research: sources/gcc/gcc/config/m68k/m68k-isas.def

## Purpose
Defines the named ISA levels exposed through `-march=` and supplies per-ISA representative devices, microarchitecture classes, and feature flags.

## Important APIs/Data Structures
- Repeated `M68K_ISA (NAME, DEVICE, MICROARCH, ISA, FLAGS)` entries.
- The table covers classic integer ISAs (`68000` through `68060`, `cpu32`) and ColdFire-style `isaa`, `isaaplus`, `isab`, `isac`.
- `FLAGS` use `FL_FOR_*` style feature bundles, sometimes combined with explicit feature flags such as `FL_CF_HWDIV`.

## Control Flow
No direct control flow. Consumers define `M68K_ISA` to turn the table into enums, option metadata, or backend dispatch data.

## Dependencies
- Depends on device names and enum values matching `m68k-devices.def`/`m68k-opts.h`.
- Parsed by `genopt.sh`, which assigns sequential integer values based on entry order.

## Integration Points
- Used to generate the `-march=` option table in `genopt.sh`.
- Intended for inclusion by M68K backend code to map ISA selections to representative hardware and flags.

## Risks
- Entry order matters for generated integer values in `m68k-tables.opt`.
- ISA names, representative devices, and flags must remain internally consistent or user options will select the wrong capability set.

## Test/Build Signals
- The main signals are stable generated `-march=` enums/options and compile tests showing each `-march=` name is accepted and drives expected instruction availability.
