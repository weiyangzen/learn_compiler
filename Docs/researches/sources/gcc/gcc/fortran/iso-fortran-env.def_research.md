# Research: sources/gcc/gcc/fortran/iso-fortran-env.def

## Purpose

`iso-fortran-env.def` declaratively defines the named constants, kind arrays, intrinsic procedures, and derived types exported by the `ISO_FORTRAN_ENV` intrinsic module. It centralizes the module surface for environment constants such as unit numbers, storage sizes, kind availability, I/O status values, coarray status codes, and compiler-identification procedures.

## Important APIs and Data Structures

- Macro hooks:
  - `NAMED_INTCST`
  - `NAMED_UINTCST`
  - `NAMED_KINDARRAY`
  - `NAMED_FUNCTION`
  - `NAMED_SUBROUTINE`
  - `NAMED_DERIVED_TYPE`
- Ordered constant definitions for:
  - atomic kinds
  - storage sizes
  - preconnected unit numbers
  - `int8/int16/int32/int64`
  - `real32/real64/real128`
  - `logical8/logical16/logical32/logical64`
  - unsigned kinds
  - `iostat_*` values
  - `stat_*` values
  - team-level constants
- Kind-array exports:
  - `character_kinds`
  - `integer_kinds`
  - `logical_kinds`
  - `real_kinds`
- Procedure exports:
  - `compiler_options`
  - `compiler_version`
- Derived types:
  - `lock_type`
  - `event_type`
  - `team_type`

## Control Flow

Like `iso-c-binding.def`, this file has no runtime control flow. Its logic is expansion-driven:

- A consumer defines the relevant `NAMED_*` macros.
- Including this file expands the ordered declarations into module metadata or symbol-construction code.
- Empty fallback macro definitions allow consumers to materialize only the categories they need.

Several definitions are computed rather than literal:

- `gfc_get_int_kind_from_width_isofortranenv(...)`
- `gfc_get_real_kind_from_width_isofortranenv(...)`
- `gfc_get_uint_kind_from_width_isofortranenv(...)`
- `get_int_kind_from_node(ptr_type_node)`
- `flag_coarray == GFC_FCOARRAY_LIB ? ... : ...`

That makes the resulting module contents configuration-sensitive.

## Dependencies

- Standard flags from `libgfortran.h`-style definitions are embedded throughout, including `GFC_STD_F2003`, `GFC_STD_F2008`, `GFC_STD_F2018`, `GFC_STD_F2023`, and `GFC_STD_UNSIGNED`.
- Many values depend on frontend globals or runtime-aligned constants:
  - `gfc_atomic_int_kind`
  - `gfc_character_storage_size`
  - `GFC_STDERR_UNIT_NUMBER`, `GFC_STDIN_UNIT_NUMBER`, `GFC_STDOUT_UNIT_NUMBER`
  - `LIBERROR_END`, `LIBERROR_EOR`, `LIBERROR_INQUIRE_INTERNAL_UNIT`
  - `GFC_STAT_*` and `GFC_CAF_*`
- The header comment says ordering matters for `.mod` backward compatibility, so module serialization depends on preserving this sequence.

## Integration Points

- This file connects frontend-visible intrinsic-module symbols to compiler/runtime constants defined elsewhere, especially I/O status codes and coarray state/status values.
- `compiler_options` and `compiler_version` map the intrinsic module to internal intrinsic IDs, linking module construction with intrinsic resolution.
- The `event_type` definition explicitly branches on `flag_coarray`, so module shape depends on the selected coarray implementation mode.
- The preconnected unit numbers and I/O status constants integrate directly with runtime I/O semantics exposed elsewhere in the frontend.

## Risks

- Backward-compatibility risk is high because entry order affects `.mod` files.
- The file mixes pure constants with configuration-dependent expressions; unsupported kinds or configuration changes can alter the module surface in subtle ways.
- Coarray-related definitions depend on build/runtime mode, so changes around `flag_coarray` can affect module ABI or semantics.
- As with other `.def` tables, local syntax can remain valid while consumer expansions or module semantics break elsewhere.

## Test and Build Signals

- Module compatibility tests are the clearest signal because the file explicitly preserves ordered `.mod` behavior.
- Intrinsic-module tests should cover visibility and values of `iostat_*`, `stat_*`, unit-number constants, and kind arrays.
- Configuration-sensitive tests are important for coarray mode and width-dependent kind discovery.
- Successful frontend builds using `ISO_FORTRAN_ENV` consumers validate macro expansion shape, but not necessarily semantic correctness across targets.
- I did not run a local build or tests for this report.
