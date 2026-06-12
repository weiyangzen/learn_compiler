# Research: sources/gcc/gcc/config/m68k/m68k-opts.h

## Purpose
Defines the core option enums for the M68K backend: supported microarchitectures and supported target devices.

## Important APIs/Data Structures
- `enum uarch_type`:
  - generated from `m68k-microarchs.def` using `u##MICROARCH`
  - extended with `ucfv5` and `unk_arch`
- `enum target_device`:
  - generated from `m68k-devices.def`
  - extended with `unk_device`

## Control Flow
No runtime logic. The file uses macro re-inclusion patterns:
- define `M68K_MICROARCH`, include `m68k-microarchs.def`, undefine;
- define `M68K_DEVICE`, include `m68k-devices.def`, undefine.

## Dependencies
- Requires the `.def` files to be present and syntactically valid.
- Consumers rely on these enums to remain stable and synchronized with generated option tables.

## Integration Points
- Shared between backend C/C++ code and option-processing infrastructure.
- Must stay aligned with `genopt.sh`, which generates user-visible option enums from the same `.def` sources.

## Risks
- Enum ordering is source-of-truth behavior. Reordering underlying `.def` entries changes enum values and can desynchronize generated tables or persisted assumptions.
- `ucfv5` is present without a matching `.def` entry in the listed files, so code must treat it deliberately rather than assuming everything originates from a table row.

## Test/Build Signals
- Signals include successful compilation of M68K backend sources and option-generation consistency between this header and `m68k-tables.opt`.
