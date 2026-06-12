# Research: sources/gcc/gcc/cobol/genutil.h

## Purpose
`genutil.h` is the public declaration surface for the COBOL front end's code-generation utility layer. It centralizes the global runtime bookkeeping nodes and the helper functions that other generator/parser modules call to compute addresses, lengths, numeric values, scaling, exceptions, and runtime argument arrays.

## Important APIs/Data Structures
- Exported global flags: `exception_location_active`, `skip_exception_processing`, and `suppress_dest_depends` influence exception emission and size/depends behavior across the front end.
- Exported filename stack: `current_filename` supports runtime error reporting and source tracking.
- Exported runtime `tree` declarations: the header publishes the `var_decl_*` globals for exception metadata, rounding digits, unique program ID, call parameter metadata, no-op insertion, entry dispatch, and pseudo-return support.
- Numeric/value helpers: `get_scaled_rdigits`, `get_scaled_digits`, `tree_type_from_digits`, `tree_type_from_size`, `tree_type_from_field`, `get_binary_value*`, `get_integer_value`, `scale_by_power_of_ten*`, and `scale_and_round`.
- Data location helpers: `get_data_address`, `refer_offset`, `refer_size_source`, `refer_size_dest`, `qualified_data_location`, `get_location`, and `get_length`.
- Refer/array marshalling helpers: `build_array_of_referlets`, `build_array_of_refers`, `build_array_of_size_t`, `refer_is_clean`, `refer_is_super_clean`, and `refer_is_working_storage`.
- Runtime/error helpers: `set_exception_code_func`, `process_this_exception`, `rt_error`, `copy_little_endian_into_place`, `parser_display_internal_field`, `get_literal_string`, `get_depending_on_value_from_odo`, and `get_time_nanoseconds`.

## Control Flow
- This header does not implement logic; its main control role is to define the shared service boundary that other COBOL front-end files can depend on without including `genutil.cc`.
- Consumers typically enter through high-level helpers such as `get_binary_value`, `refer_offset`, or `get_location`, which then cascade into storage-specific or exception-aware implementations inside `genutil.cc`.
- The `set_exception_code` macro wraps `set_exception_code_func(ec, __LINE__)`, preserving a call-site line number channel while keeping the implementation centralized.

## Dependencies
- Relies on types defined elsewhere, especially `tree`, `cbl_field_t`, `cbl_refer_t`, `cbl_round_t`, and `ec_type_t`.
- Assumes inclusion context already has the GCC and COBOL front-end type universe available; this header itself is intentionally light on includes and acts as an integration declaration file.

## Integration Points
- Included by generator modules that need layout-aware access to COBOL fields and references.
- Provides the declaration contract between `genutil.cc` and statement-oriented emitters such as arithmetic, MOVE, INSPECT, exception, and runtime interface code.
- The exposed `var_decl_*` globals let multiple modules target the same generated runtime variables instead of duplicating symbol creation.

## Risks
- The header exports a large mutable global surface. Any initialization-order mistake elsewhere can break many modules at once.
- Because many declarations depend on external type definitions, include-order errors or forward-declaration mismatches can produce fragile build failures.
- The interface is broad rather than narrow; changes in helper signatures or semantics are likely to ripple through multiple COBOL front-end files.

## Test/Build Signals
- The high number of declarations suggests this header is a core compile-time dependency; breaking it likely produces wide build fallout rather than isolated failures.
- The presence of both low-level builders and higher-level convenience helpers implies integration tests should validate call sites, not just the implementation unit.
- Macro exposure for exception handling indicates builds should cover both direct function use and macro-mediated call-site behavior.
