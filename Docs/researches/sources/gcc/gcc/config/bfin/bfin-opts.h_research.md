# Research: sources/gcc/gcc/config/bfin/bfin-opts.h

## Purpose
`bfin-opts.h` provides the Blackfin CPU enumeration used during option handling. It gives the backend a strongly named representation of supported processor variants instead of passing raw strings throughout the code.

## Important APIs/Data Structures
- `typedef enum bfin_cpu_type ... bfin_cpu_t`: enumerates supported CPUs from `BFIN_CPU_UNKNOWN` through many `BF5xx`/`BF54x` variants and `BF592`.

## Control Flow
- The file itself is declarative.
- Other code reads the selected `bfin_cpu_type` option value and branches on it, most notably to determine enabled workarounds and option validity.

## Dependencies
- Depends on GCC option parsing infrastructure elsewhere to populate a variable of this enum type.
- Used by backend code such as [`bfin.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin.cc), where `bfin_option_override()` checks `bfin_cpu_type`.

## Integration Points
- Serves as the common CPU-identity vocabulary between option parsing and backend policy.
- The enum values are likely aligned with user-facing `-mcpu=` or similar Blackfin options, though that parsing logic is outside this file.

## Risks
- Adding or renaming CPU variants requires synchronized changes in option tables and workaround tables elsewhere.
- `BFIN_CPU_UNKNOWN` has semantic weight in `bfin_option_override()`, where it enables all workarounds, so the default path is intentionally conservative.

## Test/Build Signals
- Build signal: simple header dependency with no standalone behavior.
- Useful regression coverage is option parsing plus `bfin_option_override()` behavior for selected CPUs versus `UNKNOWN`.
