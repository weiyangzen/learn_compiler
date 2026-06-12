# Research: sources/gcc/gcc/fortran/libgfortran.h

## Purpose

`libgfortran.h` is a shared contract header between the GNU Fortran frontend and the runtime library. It defines standards flags, floating-point exception masks, runtime-check masks, special unit numbers, conversion modes, runtime error/status codes, coarray-related constants, and the `bt` basic-type enumeration used by both frontend and runtime-facing code.

## Important APIs and Data Structures

- Standards and option flags:
  - `GFC_STD_F77` through `GFC_STD_F202Y`
  - combined mode masks such as `GFC_STD_OPT_F95`, `GFC_STD_OPT_F03`, `GFC_STD_OPT_F08`, `GFC_STD_OPT_F18`, `GFC_STD_OPT_F23`
- Floating-point exception and rounding-mode constants:
  - `GFC_FPE_*`
  - `GFC_FPE_DOWNWARD`, `GFC_FPE_TONEAREST`, `GFC_FPE_TOWARDZERO`, `GFC_FPE_UPWARD`, `GFC_FPE_AWAY`
  - `GFC_FPE_STATE_BUFFER_SIZE`
- Runtime-check masks:
  - `GFC_RTCHECK_*`
  - `GFC_RTCHECK_ALL`
- I/O special-unit and conversion contracts:
  - `GFC_INTERNAL_UNIT`, `GFC_INTERNAL_UNIT4`, `GFC_INVALID_UNIT`
  - `unit_convert` enum and `GFC_CONVERT_*` values
- Runtime error/status enums:
  - `libgfortran_error_codes`
  - `libgfortran_stat_codes`
  - `libgfortran_team_levels`
  - `libcaf_atomic_codes`
- Coarray reduction ABI flags:
  - `GFC_CAF_BYREF`
  - `GFC_CAF_HIDDENLEN`
  - `GFC_CAF_ARG_VALUE`
  - `GFC_CAF_ARG_DESC`
- Core shared type enum:
  - `bt` with values such as `BT_INTEGER`, `BT_REAL`, `BT_CHARACTER`, `BT_VOID`, `BT_UNSIGNED`

## Control Flow

This header has no executable control flow. Its role is to freeze constants and enums that other translation units use for control flow and ABI decisions. Effective control flow happens in consumers that branch on:

- selected language standard masks
- runtime check masks
- I/O conversion mode
- negative versus nonnegative runtime error codes
- coarray/team/atomic operation codes
- `bt` basic-type classification

The file also establishes numeric ranges and overlaps intentionally, such as negative values for `LIBERROR_END` and `LIBERROR_EOR`, and the shared bit position used by both `GFC_STD_F202Y` and `GFC_STD_UNSIGNED`.

## Dependencies

- Several comments declare synchronization requirements:
  - standard flag definitions must stay in sync with `gfortran.texi`
  - `unit_convert` values must stay in sync with `GFC_FLAG_CONVERT_*` in `gcc/flag-types.h`
  - `libgfortran_stat_codes` must stay in sync with `libgfortran/caf/libcaf.h`
- Frontend and runtime code both depend on these exact numeric values for diagnostics, option handling, ABI signaling, and intrinsic-module constants.

## Integration Points

- The header underpins several other listed files:
  - `io.cc` uses I/O-related unit and error concepts that match these definitions.
  - `iso-fortran-env.def` exports constants such as unit numbers, `LIBERROR_*`, `GFC_STAT_*`, and team levels drawn from this contract.
  - `iso-c-binding.def` and `iresolve.cc` rely on the `bt` universe and standards flags.
- The shared `bt` enum is especially important because it is used in both frontend semantic code and runtime I/O handling, making it a cross-layer type taxonomy.
- The option-mask definitions make this file a policy boundary: language mode selection elsewhere ultimately maps back to these constants.

## Risks

- The header is a high-impact compatibility surface. Changing numeric values can silently break frontend/runtime interoperability, option decoding, or intrinsic-module semantics.
- Multiple external synchronization requirements increase maintenance risk; a local edit may require coordinated updates in documentation, driver flags, or libcaf headers.
- Reuse of bit positions for `GFC_STD_F202Y` and `GFC_STD_UNSIGNED` is intentional but subtle, and can confuse future maintenance if the contextual meaning is not preserved.
- Because many downstream checks compare raw integers or bitmasks, mistakes here can propagate broadly before becoming visible.

## Test and Build Signals

- The repeated "keep in sync" comments are strong build and maintenance signals: this header is treated as an ABI/documentation contract, not just an internal helper.
- Build success across frontend, libgfortran, and coarray components is an immediate compatibility signal because all of them include or mirror these values.
- Regression tests for standards modes, `ISO_FORTRAN_ENV` constants, runtime I/O error reporting, conversion modes, and coarray status handling are the likely end-to-end validation paths.
- There is no executable logic here, so meaningful verification is integration-focused rather than unit-focused.
- I did not run a local build or tests for this report.
