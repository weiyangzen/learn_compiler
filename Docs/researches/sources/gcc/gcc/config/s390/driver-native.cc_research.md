# Research: sources/gcc/gcc/config/s390/driver-native.cc

## Purpose
`driver-native.cc` implements S/390 host CPU autodetection for GCC driver options such as `-march=native` and `-mtune=native`. It inspects the running Linux system and rewrites those driver options into explicit `-march=` or `-mtune=` values.

## Important APIs/Data Structures
- Main entry point:
  - `const char * s390_host_detect_local_cpu (int argc, const char **argv)`
- Local state inside the detector:
  - `cpu`, `options`: output fragments.
  - feature flags: `has_features`, `has_processor`, `is_cpu_z9_109`, `has_highgprs`, `has_dfp`, `has_te`, `has_vx`, `has_opt_esa_zarch`.
  - `buf[256]`: line buffer for `/proc/cpuinfo`.
- Key external helpers used:
  - `fopen`, `fgets`, `fclose`, `strstr`, `strtol`, `strchr`, `ISSPACE`
  - GCC string helpers `startswith` and `concat`

## Control Flow
- The function validates that the spec argument is either `"arch"` or `"tune"`. Any other request returns `NULL`.
- It scans the extra spec arguments for `"mesa_mzarch"` so it knows whether the command line already forced ESA/zarch mode.
- It opens `/proc/cpuinfo` and reads until it finds both a `processor` line and a `features` line.
- The `processor` line path extracts the machine ID, maps it through a switch, and selects a CPU name such as `z900`, `z13`, `z15`, `arch14`, or `arch15`.
- The `features` line path tokenizes the features list and records support for decimal floating point (`dfp`), transactional execution (`te`), vector extensions (`vx`), and `highgprs`.
- For `-march=native`, it may append disabling options like `-mno-htm` or `-mno-vx`, and it may add `-mzarch` when `highgprs` is present and the user did not already specify `-mesa`/`-mzarch`.
- A special case rewrites detected `z9-109` with `dfp` support to `z9-ec`.
- The function returns a concatenated explicit option string like `-march=zEC12 -mno-vx`.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, and `tm.h`.
- Assumes a Linux host with readable `/proc/cpuinfo`.
- Relies on GCC driver/spec infrastructure to call this function from `%:local_cpu_detect(args)` expansions in `gcc.cc`.

## Integration Points
- Consumed by GCC driver specs for S/390 native tuning/architecture selection.
- Interacts with user command-line options indirectly through the `"mesa_mzarch"` argument convention.
- Outputs concrete flags that downstream assembler/backend configuration consumes.

## Risks
- It is Linux-specific because it hardcodes `/proc/cpuinfo`.
- Defaulting unknown machine IDs to `"arch15"` is pragmatic but optimistic; on future or unusual hardware that may produce an unsupported or overly aggressive target.
- Feature parsing is string-based and sensitive to `/proc/cpuinfo` format changes.
- The logic explicitly disables HTM/VX when absent but never enables them explicitly, so correctness depends on backend defaults matching the selected CPU string.

## Test/Build Signals
- Compile-time signal is simple: one exported function with standard libc and GCC helper dependencies.
- Runtime confidence depends on tests that mock or cover `/proc/cpuinfo` variants for:
  - older machine IDs,
  - new unknown machine IDs,
  - z9-109 with and without `dfp`,
  - missing `te`/`vx`/`highgprs`,
  - user-specified `-mesa`/`-mzarch` interactions.
- Returning `NULL` on parse failure is an important fallback path the driver must tolerate.

