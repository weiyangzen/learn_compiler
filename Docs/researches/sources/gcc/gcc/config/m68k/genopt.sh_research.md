# Research: sources/gcc/gcc/config/m68k/genopt.sh

## Purpose
Generates `m68k-tables.opt` from the declarative `.def` tables for devices, microarchitectures, and ISAs. It is a small build-time code generator, not a runtime compiler component.

## Important APIs/Data Structures
- Shell heredocs emit three `Enum` blocks for:
  - `target_device`
  - `uarch_type`
  - `m68k_isa`
- Three `awk` passes parse:
  - `m68k-devices.def` via `M68K_DEVICE`
  - `m68k-microarchs.def` via `M68K_MICROARCH`
  - `m68k-isas.def` via `M68K_ISA`

## Control Flow
- Emit a fixed file header and the `target_device` enum description.
- Run `awk` over `m68k-devices.def`, extracting string names and enum values into repeated `EnumValue` records.
- Emit the `uarch_type` block, then parse `m68k-microarchs.def` similarly, prefixing emitted values with `u`.
- Emit the `m68k_isa` block, then enumerate `m68k-isas.def` entries by assigning sequential integer values in `awk`.

## Dependencies
- Requires POSIX shell, `cat`, and `awk`.
- Expects the first positional argument to be the directory containing the three `.def` files.
- Depends on stable token formatting in the `.def` macros because parsing uses a field separator over parentheses, commas, and whitespace.

## Integration Points
- Used during GCC build generation to create option tables consumed by the options machinery.
- Couples directly to `m68k-devices.def`, `m68k-microarchs.def`, and `m68k-isas.def`.
- Must stay consistent with the enum definitions emitted in `m68k-opts.h`.

## Risks
- The parser is intentionally simple and format-sensitive. Changes to macro layout, quoting, or line wrapping in the `.def` files can break generation.
- The ISA values are assigned by position, so reordering `m68k-isas.def` changes emitted numeric values.

## Test/Build Signals
- Primary signal is successful generation of `m68k-tables.opt` during the build.
- Good validation points are diff stability of generated output and option parsing tests for `-mcpu=`, `-mtune=`, and `-march=`.
