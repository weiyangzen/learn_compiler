# Chunk Research: chunk_c8aacdd29d76_0001

Source path: `sources/gcc/libgcobol/libgcobol.cc`
Line range: 1-8747

## Scope

This chunk covers the beginning and large middle of `libgcobol.cc`, a GCC COBOL runtime implementation. It includes runtime global state, exception/declarative status scaffolding, program state management, numeric conversion and rounding, date/time intrinsics, comparison and collation helpers, table/file sort and merge support, variable initialization, MOVE and DISPLAY/ACCEPT support, STRING support, floating-point conversion, bit operations, UPSI initialization, classification predicates, encoding conversion helpers, and the first part of environment-variable ACCEPT handling.

The chunk ends inside `accept_envar` at line 8747, immediately after `exception_raise(ec_argument_imp_environment_e);`; the closing return/brace and public wrappers begin outside this chunk.

## APIs and Entry Points

Exported C runtime APIs visible in this chunk include:

- `__gg__set_truncation_mode`, `__gg__current_collation`, `__gg__abort`, `__gg__mabort`.
- Locale/program state helpers: `__gg__get_decimal_point`, `__gg__get_decimal_separator`, `__gg__get_default_currency_string`, `__gg__set_program_name`, `__gg__push_program_state`, `__gg__pop_program_state`, `__gg__decimal_point_is_comma`, `__gg__initialization_values`, `__gg__init_program_state`.
- Numeric helpers: `__gg__power_of_ten`, `__gg__scale_by_power_of_ten_1`, `__gg__scale_by_power_of_ten_2`, `__gg__dirty_to_binary_source`, `__gg__dirty_to_binary`, `__gg__dirty_to_float`, `__gg__get_integer_binary_value`, `__gg__double_to_target`, `__gg__binary_value_from_field`, `__gg__binary_value_from_qualified_field`, `__gg__float128_from_field`, `__gg__float128_from_qualified_field`, `__gg__integer_from_qualified_field`, `__gg__int128_to_field`, `__gg__int128_to_qualified_field`, `__gg__float128_to_field`, `__gg__float128_to_qualified_field`.
- Date/time helpers: `__gg__field_from_string`, `__gg__get_date_yymmdd`, `__gg__get_date_yyyymmdd`, `__gg__get_date_yyddd`, `__gg__get_yyyyddd`, `__gg__get_date_dow`, `__gg__clock_gettime`, `__gg__get_date_hhmmssff`.
- Comparison and class condition helpers: `__gg__setop_compare`, `__gg__compare_field_class`, `__gg__compare_2`, `__gg__compare`.
- Sorting/merging: `__gg__sort_table`, `__gg__file_sort_ff_input`, `__gg__file_sort_ff_output`, `__gg__sort_workfile`, `__gg__merge_files`.
- Initialization and movement: `__gg__initialize_variable`, `__gg__initialize_variable_clean`, `__gg__memdup`, `__gg__psz_to_alpha_move`, `__gg__move`, `__gg__move_literala`.
- Display/input/string: `__gg__string`, `__gg__display`, `__gg__display_clean`, `__gg__display_string`, `__gg__accept`.
- Bit/class/encoding helpers: `__gg__bitop`, `__gg__bitwise_op`, `__gg__onetime_initialization`, `__gg__classify`, `__gg__convert_encoding`, `__gg__convert_encoding_length`.

Important internal helpers include `ec_status_t`, `program_state`, `edited_to_binary`, endian conversion helpers, `get_binary_value_local`, `value_is_too_big`, `int128_to_int128_rounded`, `f128_to_i128_rounded`, `int128_to_field`, `format_for_display_internal`, `compare_88`, `get_float128`, `interconvert`, `compare_strings`, `compare_two_records`, `sort_contents`, `init_var_both`, `alpha_to_alpha_move_from_location`, `alpha_to_alpha_move`, `move_string`, `brute_force_trim`, `normalize_for_inspect_format_4`, `display_both`, `mangler_core`, `not_mangled_core`, `float128_to_int128`, `float128_to_location`, classification helpers, and partial `accept_envar`.

## Control Flow

Program initialization flows through `__gg__onetime_initialization` for UPSI setup and `__gg__init_program_state`/`initialize_program_state` for encoding, collation, currency, decimal, quote, low/high value, and initial-character defaults. Nested program calls use `__gg__push_program_state` and `__gg__pop_program_state` to snapshot/restore global runtime settings.

Exception/declarative state is represented early but not fully completed in this chunk. `ec_status_t::update` snapshots the global exception code, source location, statement text, stashed file status from `__gg__file_stashed`, enabled exception set, and declaratives. Later chunks are expected to perform matching and default handling using this state.

Numeric conversion generally flows through `get_binary_value_local` for source-to-`__int128` extraction and `int128_to_field` for `__int128`-to-target writes. `get_binary_value_local` dispatches by `cblc_field_t::type` across display, edited, binary, Bin5/index/pointer, packed, literal, and alphanumeric/group dirty-string cases. `int128_to_field` applies scaled PICTURE handling, decimal alignment, rounding, size-error detection, sign handling, and then writes bytes according to target representation.

Floating conversion has two directions. `get_float128`/`__gg__float128_from_*` normalize float and numeric fields to `GCOB_FP128`; `float128_to_location` writes `GCOB_FP128` back into float or fixed-point targets, using `float128_to_int128` and rounding/error bits for fixed-point targets.

Comparison starts in `__gg__compare`, which prepares offsets/sizes and delegates to `__gg__compare_2`. That dispatcher handles class-condition RHS, figurative constants, alpha-alpha comparisons, numeric-numeric comparisons, float/numeric mixed comparisons, and alpha/numeric pseudo-move comparisons. If no direct rule matches, it recursively swaps operands once and reverses the result. String comparison uses `interconvert` to normalize encodings, `compare_strings` to handle ALL/repeated strings and space extension, and `uber_compare`/`collation_position` for collation-aware character comparison.

Sorting uses a global `sorter` descriptor. `__gg__sort_table` copies table rows into a normalized memory buffer with record-size prefixes, sorts record offsets with `std::sort`, then writes records back. `__gg__sort_workfile` reads a work file into the same offset-buffer shape, sorts it, reopens the work file for writing, and writes sorted records back. `__gg__merge_files` repeatedly selects the smallest current record among already sorted input files and writes it to the work file, raising `ec_sort_merge_sequence_e` if an input sequence regresses.

Variable initialization enters `init_var_both` through `__gg__initialize_variable` or `__gg__initialize_variable_clean`. It resolves child data pointers from parents, skips BASED/external/redefined/level 66/level 88 and parent-initialized cases, temporarily masks `blank_zero_e`, then initializes each table occurrence by type using explicit initial bytes, default bytes, spaces, zeroes, signs, or null pointer values.

MOVE processing enters `__gg__move` or literal-specific `__gg__move_literala`. The dispatcher coerces refmods to alphanumeric, handles some figurative constants to numeric storage with direct fill, then branches by destination type. Alpha moves use encoding conversion and justification/fill in `alpha_to_alpha_move*`; numeric moves use binary extraction and `__gg__int128_to_qualified_field`; float sources and targets use float conversion helpers; edited destinations format through display strings and picture conversion helpers.

Display enters `display_both`, formats fields with `format_for_display_internal`, converts to console encoding with `__gg__iconverter`, writes to a supplied descriptor, and optionally writes newline. ACCEPT reads from stdin one byte at a time, with special CONSOLE behavior for newline termination and SYSIN/SYSIPT punched-card-like behavior, then moves or parses the buffer into the target field.

`__gg__string` implements COBOL STRING. It takes compact integer counts and `cblc_referlet_t` references, normalizes source and delimiter fields to UTF-32 with `normalize_for_inspect_format_4`, copies source text up to delimiters into the destination encoding, detects overflow, and updates an optional POINTER field.

The chunk ends during environment-variable accept support. `accept_envar` converts and trims an environment variable name, calls `getenv`, writes a found value to the target with `__gg__field_from_string`, and raises `ec_argument_imp_environment_e` on miss.

## State

Global exception and runtime location variables are declared near the top: `__gg__exception_code`, file status/name, program/section/paragraph/source/line/statement, default compute error, `__gg__rdigits`, `__gg__main_called`, `__gg__entry_index`, and `__gg__unique_prog_id`.

Static exception snapshots include `last_exception_*`, `last_exception_file_*`, `sv_from_raise_statement`, `ec_status`, `ec_stack`, `enabled_ECs`, and `declaratives`. This chunk initializes and updates some of that state but later chunks appear responsible for full exception matching, clearing, and default handling.

Call/entry state includes `accessible_programs`, `accessible_pointers`, `__gg__call_parameter_signature`, `__gg__call_parameter_count`, `__gg__call_parameter_lengths`, `__gg__entry_location`, and `__gg__exit_address`. These globals are mostly declared here and used more fully outside this line range.

Program configuration state is stored in `program_states`, a stack of `program_state` values. Macros `collated`, `program_name`, and `currency_signs` read/write the current stack top. Global runtime variables such as `__gg__decimal_point`, `__gg__decimal_separator`, `__gg__quote_character`, `__gg__display_encoding`, `__gg__national_encoding`, `__gg__currency_signs`, `__gg__working_init`, and `__gg__local_init` are synchronized from this stack.

Sort state is held in static `encoding_for_sort` and static `for_sort_table sorter`; all sort/merge comparison helpers rely on this shared global descriptor.

Other static mutable state includes `truncation_mode`, `sv_suppress_eof_ec`, static reusable display/move buffers inside helper functions, and static formatting buffers returned by name mangling helpers.

## Dependencies

This code depends heavily on project headers and runtime contracts:

- `common-defs.h`, `libgcobol.h`, `io.h`, `gcobolio.h`, `gfileio.h`, `ec.h`, `exceptl.h`, `charmaps.h`, `valconv.h`, `libgcobol-fp.h`, and `stringbin.h`.
- COBOL runtime structs/enums such as `cblc_field_t`, `cblc_file_t`, `cblc_referlet_t`, `cbl_encoding_t`, `cbl_field_type_t`, `cbl_round_t`, `classify_t`, `bitop_t`, `ec_type_t`, `file_status_t`, file organization/status enums, and field attribute bits.
- Encoding helpers `__gg__get_charmap`, `__gg__iconverter`, `__gg__miconverter`, `__gg__realloc_if_necessary`, and charmap methods such as `getch`, `putch`, `memset`, `mapped_character`, `stride`, `figconst_character`, `decimal_point`, and sign-digit helpers.
- Numeric packing/editing helpers from other files: `__gg__numeric_display_to_binary`, `__gg__packed_to_binary`, `__gg__binary_to_string_encoded`, `__gg__binary_to_string_ascii`, `__gg__binary_to_packed`, `__gg__string_to_numeric_edited`, `__gg__string_to_alpha_edited`, `__gg__remove_trailing_zeroes`.
- File I/O helpers `__gg__file_read`, `__gg__file_write`, and `__gg__file_reopen`.
- Exception helpers `exception_raise`, `__gg__file_stashed`, and later exception APIs outside this range.
- Platform APIs and C/C++ libraries: `malloc/realloc/free`, `memcpy/memmove/memset`, `abort`, `getenv`, `read`, `write`, `clock_gettime`/`gettimeofday`, `localtime/localtime_r`, `mktime`, `strtod`, `strtofp128`, `strfromfp128`, wide classification functions, `std::vector`, `std::stack`, `std::unordered_map`, `std::sort`, and `std::u32string`.

## Risks and Edge Cases

The file uses many static/global mutable buffers and state holders. `program_states`, `sorter`, `encoding_for_sort`, `ec_status`, static formatting buffers, and static display/move buffers make these routines non-reentrant and likely not thread-safe.

Several helpers abort on unsupported or unexpected inputs rather than returning recoverable errors: unknown field types in conversion, display, move, classification, numeric-edited class tests, unsupported class types, and invalid power-of-ten exponents.

The requested line range ends inside `accept_envar`; a chunk-only reader cannot confirm its cleanup/return path or the exported wrappers without the next chunk.

`DEBUG_MALLOC` defines a replacement `malloc` that calls `malloc` recursively in this file if enabled as written, which would be dangerous unless macro/interposition behavior elsewhere changes resolution.

Some validation logic looks suspicious in this chunk. In `is_numeric_display_numeric`, the separate-sign checks use `if (digits < digits_e || sign not +/-)`, which appears to fail whenever there is room for a sign rather than when there is not; this may be intentional only if surrounding pointer movement semantics differ, but it is worth cross-checking with tests.

`__gg__dirty_to_float` decrements `length` by characters but uses `charmap->getch` with potentially multi-byte encodings; unlike `__gg__dirty_to_binary`, it does not consistently subtract `stride`, so non-single-byte numeric text could be mishandled.

`move_string` computes `count = min(dest_length, source_length)` before conversion and then copies from `converted`, but `source_length` may differ from converted byte length when encodings have different strides.

`format_for_display_internal`, `__gg__compare_2`, `display_both`, and MOVE logic often use static malloc buffers and `strlen` on data that may be in multi-byte encodings or may include NUL-like bytes. Some branches account for charmap stride, but coverage is uneven.

Sort/merge uses the global `sorter` descriptor and shared `encoding_for_sort`; nested or concurrent sorts would corrupt comparison context.

Several memory allocations use `malloc`/`realloc` without immediate null checks, though many use `massert`. Some `realloc` calls assign directly to the live pointer, losing the old pointer on failure.

Numeric overflow/size handling is partly encoded as `compute_error` bits and partly as truncation behavior. The exact runtime exception path for these bits is outside this chunk.

Floating NaN/Inf detection in `float128_to_int128` compares with `INFINITY` and `NAN`; direct `value == NAN` is normally false for NaN, so underflow/invalid handling may depend on later code or may be incomplete.

## Unresolved Cross-Chunk References

`__gg__move` is forward-declared at line 83 and fully implemented in this chunk, but many helper functions it calls are defined elsewhere: string/packed/numeric editing, charmap conversion, allocation growth, and exception helpers.

Exception handling is only partially visible. This chunk defines state and `ec_status_t`, but functions such as `__gg__check_fatal_exception`, `__gg__exception_push`, `__gg__exception_pop`, `__gg__clear_exception`, `__gg__match_exception`, `__gg__set_exception_code`, and exception intrinsic functions are outside this range.

Dynamic call and ENTRY-related globals are declared here, but routine lookup, cancellation, command-line argument handling, and call stack APIs begin later in the file.

`accept_envar` is incomplete at the line boundary. Lines after 8747 are needed to confirm return behavior and to document exported environment-variable ACCEPT wrappers such as `__gg__accept_envar`.

The file sort functions depend on file I/O semantics and status fields from `gfileio`/`gcobolio`; the actual read/write/open behavior and how `sv_suppress_eof_ec` interacts with exception setting are outside this chunk.

The exact definitions of field attribute bits, encoding constants, figurative constant data globals, default high/low value behavior, and `MAX_FIXED_POINT_DIGITS` come from included headers or other source files.
