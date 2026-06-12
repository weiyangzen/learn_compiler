# Research: sources/gcc/gcc/config/gcn/gen-opt-tables.awk

## Purpose
This AWK script generates `gcn-tables.opt` entries from `gcn-devices.def`, creating the enum table that maps `-march=` GPU strings onto GCC's `enum processor_type` values for the GCN backend.

## Important APIs/Data Structures
- `BEGIN` emits the full `.opt` file preamble plus a single `Enum` block:
  - `Name(gpu_type) Type(enum processor_type)`
  - description text `GCN GPU type to use:`
- For each `GCN_DEVICE(` line, the script emits:
  - `EnumValue`
  - `Enum(gpu_type) String(<device-name>) Value(PROCESSOR_<NAME>)`

## Control Flow
- `BEGIN` sets the field separator to parse macro-like input and writes the generated-file header and enum declaration.
- The only record-processing rule matches `^GCN_DEVICE\(` and outputs one `EnumValue` stanza per device.
- There is no validation logic beyond the pattern match; the script is intentionally minimal and linear.

## Dependencies
- Depends on `gcn-devices.def` containing `GCN_DEVICE(name, NAME, ...)` records with stable positional fields.
- Its output must match the `enum processor_type` names generated elsewhere in GCC option machinery.

## Integration Points
- The generated `gcn-tables.opt` feeds GCC's option-generation pipeline so the `gpu_type` option table understands all supported GCN architecture strings.
- The emitted `PROCESSOR_<NAME>` values connect command-line parsing to backend target selection used by other GCN configuration code.

## Risks
- Because it relies solely on positional fields, any format change in `gcn-devices.def` will corrupt option-table output.
- Missing validation means malformed input could still produce syntactically plausible but semantically wrong `.opt` entries.

## Test/Build Signals
- Build-time option generation is the main signal: malformed output would fail `.opt` processing or later enum references.
- The deterministic, comment-heavy output indicates this is a generated build artifact expected to remain read-only.
