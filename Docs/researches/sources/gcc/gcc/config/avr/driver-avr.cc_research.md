# Research: sources/gcc/gcc/config/avr/driver-avr.cc

## Purpose
`driver-avr.cc` implements AVR-specific GCC driver spec functions. It validates `-mmcu` usage, computes the `-specs=` file selection for device specs, decides when device libraries should be suppressed, and normalizes the coupled `-mdouble=` / `-mlong-double=` options.

## Important APIs/Data Structures
- `avr_devicespecs_file(int argc, const char **argv)`: validates MCU naming and returns an expanded specs fragment.
- `avr_no_devlib(int argc, const char **argv)`: returns a spec fragment suppressing device libs for core names.
- `avr_double_lib(int argc, const char **argv)`: reconstructs coherent `-mdouble` and `-mlong-double` options from potentially conflicting user inputs.
- `X_NODEVLIB`: reusable spec fragment removing `-nodevicelib` and `-nodevicespecs`.

## Control Flow
- `avr_devicespecs_file` handles three cases by `argc`: hard failure on zero args, a special unresolved-path bypass for one arg equal to `"device-specs"`, and general MCU parsing otherwise.
- It then verifies that repeated `-mmcu` values are identical and rejects illegal characters in device names.
- On success it returns a composed spec string selecting `device-specs/specs-<mmcu>` and, when AVR-LibC is enabled, injects a `no-devlib` decision for core names.
- `avr_no_devlib` scans arguments and uses `avr_get_parch` to identify architecture/core names.
- `avr_double_lib` starts from configure-time defaults and rewrites both floating-type options to a compatible pair.

## Dependencies
- Depends on GCC driver infrastructure such as `concat`, diagnostics, `verbose_flag`, and spec-function invocation.
- Depends on AVR target data through `AVR_MMCU_DEFAULT` and `avr_get_parch`.
- Its emitted spec fragments are consumed by the spec layout defined in [`avr.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avr.h) and [`specs.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/specs.h).

## Integration Points
- Registered from `avr.h` via `EXTRA_SPEC_FUNCTIONS`.
- Selects the generated specs emitted by [`gen-avr-mmcu-specs.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/gen-avr-mmcu-specs.cc).
- Coordinates with [`avrlibc.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/avr/avrlibc.h) by controlling when device libs and device specs participate.

## Risks
- The path-resolution bypass for unresolved `"device-specs"` is deliberately a workaround; changing it risks breaking testsuite or build-directory behavior.
- Input validation is strict but narrow; any mismatch with actual accepted MCU naming conventions will reject valid devices or accept inconsistent forms.
- `-mdouble` and `-mlong-double` semantics are coupled to configure-time feature macros; if those drift from `config.gcc`, the function returns incorrect driver rewrites.

## Test/Build Signals
- Build signal: these functions must be reachable through driver spec expansion rather than direct user code.
- Strong regression targets are `-###`/spec-expansion tests for repeated `-mmcu`, core versus device names, malformed names, and all double/long-double combinations.
- AVR-LibC-enabled builds should test the `no-devlib` path specifically because it is conditionally compiled.
