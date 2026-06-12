# Research: sources/gcc/gcc/config/rs6000/genopt.sh

## Purpose
This shell script generates the `rs6000-tables.opt` enumeration section for RS/6000 `-mcpu=` and `-mtune=` option parsing by reading `rs6000-cpus.def`.

## Important APIs/Data Structures
- The script emits a fixed header that defines the `rs6000_cpu_opt_value` enum and a special `native` driver-only value `RS6000_CPU_OPTION_NATIVE`.
- An `awk` program scans `rs6000-cpus.def` for `RS6000_CPU(...)` entries, extracts the CPU name string, and assigns monotonically increasing integer values.
- The generated output format is GCC `.opt` syntax with repeated `EnumValue` blocks.

## Control Flow
The script first prints a static prologue with `cat <<EOF`. It then runs `awk -F'[(, \t]+'` on `$1/rs6000-cpus.def`, increments a `value` counter for each `RS6000_CPU` record, and prints one enum entry per CPU. There is no validation beyond pattern matching the expected macro lines.

## Dependencies
- Requires POSIX `sh`, `cat`, and `awk`.
- Expects its first argument to be a directory containing `rs6000-cpus.def`.
- Assumes `rs6000-cpus.def` encodes CPU definitions in the `RS6000_CPU(...)` macro form the field splitter understands.

## Integration Points
- Runs as part of GCC build-time table generation for RS/6000 options.
- Its output feeds GCC's option parser generation, which in turn affects `-mcpu=` and `-mtune=` accepted values in the driver and compiler proper.
- The `native` enum constant aligns with host-detection logic implemented elsewhere, notably in `driver-rs6000.cc`.

## Risks
- The parser is intentionally lightweight; formatting changes in `rs6000-cpus.def` could cause missed or malformed enum entries without a clear diagnostic.
- Integer values depend on source-file order, so reordering CPU definitions changes generated enum numbers and any code that assumes stable ordinal values would be fragile.
- The script does not guard against duplicate CPU names.

## Test/Build Signals
- Successful regeneration of `rs6000-tables.opt` during the build is the direct signal.
- Option-parser tests should confirm that every CPU name from `rs6000-cpus.def` is accepted by `-mcpu=` and `-mtune=`.
- Unexpected diffs in generated `.opt` output after CPU-table edits are a useful review signal.
