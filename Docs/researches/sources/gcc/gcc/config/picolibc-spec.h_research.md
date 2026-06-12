# Research: sources/gcc/gcc/config/picolibc-spec.h

## Purpose
This header provides common GCC driver specs for targets that use Picolibc. It sets default TLS policy, forwards `--printf`/`--scanf` tuning options to both preprocessing and linking, injects a default linker script when available, and standardizes crt/lib ordering.

## Important APIs/Data Structures
- `PICOLIBC_LD`: default linker script filename.
- `OS_CC1_SPEC`: defaults TLS to `local-exec` unless overridden.
- `LIBC_CPP_SPEC`: forwards `-printf=` and `-scanf=` as `_PICOLIBC_*` macros.
- `LIBC_LINK_SPEC`: conditionally adds `-T picolibc.ld` and symbol aliases for `vfprintf`/`vfscanf`.
- `LIB_SPEC`: wraps libc, optional OS lib, and libgcc in a `--start-group/--end-group`.
- `STARTFILE_SPEC`: selects alternate `crt0` variants.
- `EH_TABLES_CAN_BE_READ_ONLY = 1`.

## Control Flow
- Compiler driver processing adds TLS defaults during cc1 invocation.
- The preprocessor sees `_PICOLIBC_PRINTF`/`_PICOLIBC_SCANF` only when those options are present.
- Link-spec expansion checks whether the linker script exists and only injects it when not doing shared, relocatable, or explicit `-T` links.

## Dependencies
- Uses GCC driver spec functions such as `%:if-exists-then-else` and `%:find-file`.
- Assumes Picolibc naming conventions for linker scripts, crt0 variants, and internal `__*_vfprintf`/`__*_vfscanf` entry points.

## Integration Points
- Shared configuration layer for any Picolibc-based target.
- Affects preprocess, cc1, and final link command generation.

## Risks
- Driver-spec strings are dense and easy to break with small syntax mistakes.
- The injected symbol aliases assume Picolibc internal symbol naming remains stable.
- Defaulting TLS to local-exec is efficient but can be wrong if a target’s runtime model changes.

## Test/Build Signals
- Driver `-dumpspecs` or option-expansion tests are the direct build-time signal.
- Link tests with and without `-shared`, `-r`, `-T`, `-printf=`, `-scanf=`, and alternate `-crt0=` validate behavior.
