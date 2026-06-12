# Research: sources/gcc/gcc/config/m68k/m68k-microarchs.def

## Purpose
Defines the microarchitecture names exposed through `-mtune=` and maps each to a representative device, ISA, and feature set.

## Important APIs/Data Structures
- Repeated `M68K_MICROARCH (NAME, DEVICE, MICROARCH, ISA, FLAGS)` entries.
- Covers classic cores (`68000`, `68020-40`, `68020-60`, etc.) and ColdFire families (`cfv1` through `cfv4e`).
- The `MICROARCH` field is reused by `m68k-opts.h` to create `enum uarch_type` values with a `u` prefix.

## Control Flow
No executable logic. Consumers repeatedly include the file with different `M68K_MICROARCH` definitions.

## Dependencies
- Depends on valid device enum values and flag names known to the M68K backend.
- Parsed by `genopt.sh` and included by `m68k-opts.h`.

## Integration Points
- Generates `enum uarch_type` entries in `m68k-opts.h`.
- Generates `-mtune=` option values in `genopt.sh`.
- Provides tuning taxonomy for the M68K backend scheduler/cost logic.

## Risks
- The file mixes tuning and capability-related flags; if the backend assumes one without the other, tuning selection can accidentally influence correctness-sensitive feature decisions.
- Like the other `.def` files, it is format-sensitive for build scripts.

## Test/Build Signals
- Signals include successful `-mtune=` parsing and scheduler/tuning regression tests that confirm each name maps to the intended microarchitecture class.
