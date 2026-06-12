# Research: sources/gcc/gcc/cobol/genutil.cc

## Purpose
`genutil.cc` is the COBOL front end's code-generation utility implementation. It converts parsed COBOL field/refer metadata into GCC `tree` expressions, runtime helper calls, offsets, lengths, exception updates, and numeric conversions that later code generators can reuse instead of rebuilding low-level storage logic per statement.

## Important APIs/Data Structures
- Global exception/codegen state: `exception_location_active`, `skip_exception_processing`, `suppress_dest_depends`, `current_filename`, and the many `var_decl_*` `tree` globals that model runtime bookkeeping variables such as `__gg__exception_code`, `__gg__rdigits`, `__gg__main_called`, and call metadata.
- Numeric shape helpers: `get_scaled_rdigits`, `get_scaled_digits`, `tree_type_from_digits`, `tree_type_from_size`, and `tree_type_from_field` map COBOL numeric declarations to GCC integer/float types.
- Value extraction APIs: the overloaded `get_binary_value_tree`, `get_binary_value(tree&, const cbl_refer_t&, tree)`, `get_integer_value`, `get_location`, and `get_length` are the main read-side entry points used by higher-level generators.
- Addressing/substring helpers: `get_data_offset`, `get_data_address`, `refer_offset`, `refer_size_source`, `refer_size_dest`, `qualified_data_location`, `get_and_check_refstart_and_reflen`, and ODO helpers compute byte-accurate locations for subscripts, refmods, and `OCCURS DEPENDING ON`.
- Conversion backends: `binary_from_FldNumericBin5`, `binary_from_FldNumericBinary`, `binary_from_FldNumericDisplay`, `binary_from_FldPacked`, `binary_from_FldFloat`, plus helpers such as `d_and_q_num_disp`, `make_dp2bin_decl`, and `d_and_q_packed`.
- Exception/runtime support: `set_exception_code_func`, `process_this_exception`, `rt_error`, `copy_little_endian_into_place`, `build_array_of_referlets`, `build_array_of_refers`, `build_array_of_size_t`, `parser_display_internal_field`, and `get_time_nanoseconds`.

## Control Flow
- Type/scale normalization happens first. Helpers decide whether a field is scaled, signable, pure integer, variable-length, or intermediate, which influences every later code path.
- Offset calculation is central. `get_data_offset` fast-paths literal-only subscripts/refmods when no bounds exceptions are enabled; otherwise it emits runtime trees that validate subscripts, ODO values, and refmods before producing a `SIZE_T` byte offset.
- Read-side conversion fans out by field type. `get_binary_value(tree&, refer, type)` dispatches to storage-specific decoders for binary, display, packed, float, literal, index, pointer, and `ADDRESS OF` cases.
- Numeric display and packed-decimal decoding use divide-and-conquer accumulation (`d_and_q_num_disp`, `d_and_q_packed`) rather than naive digit loops, explicitly trading source complexity for better generated code under both optimized and unoptimized builds.
- Exception-aware helpers mutate shared runtime variables while continuing code generation. For example, refmod/subscript/ODO checks set exception codes and clamp returned offsets/lengths to safe fallback values instead of aborting compilation.
- Write-side helpers such as `copy_little_endian_into_place` and scaling routines perform range checks, endian layout, and decimal scaling so statement-specific generators can emit assignment logic with consistent runtime behavior.

## Dependencies
- GCC middle-end/front-end APIs: `tree`, `langhooks`, `fold-const`, `stor-layout`, `function`, `dumpfile`, and many `build_*`/type utilities.
- COBOL front-end headers: `util.h`, `cbldiag.h`, `symbols.h`, `gengen.h`, `inspect.h`, `genapi.h`, `structs.h`, `show_parse.h`, and `exceptg.h`.
- Runtime library headers from `libgcobol`: `ec.h`, `common-defs.h`, `io.h`, `gcobolio.h`, `charmaps.h`, and `exceptl.h`.
- The file assumes the `gg_*` builder abstraction layer is available for emitting GCC trees and runtime calls.

## Integration Points
- Used by statement/codegen modules that need consistent access to COBOL data layout, especially arithmetic, MOVE/display, INSPECT-related code, exception propagation, and runtime helper invocation.
- Shares exception enablement with `cdf_enabled_exceptions()` and diagnostic/runtime conventions with `messages.cc` and `cbldiag.h`.
- Consumes `cbl_field_t` and `cbl_refer_t` structures that are prepared by parsing/semantic analysis, so it sits between semantic representation and final GCC tree emission.
- Exposes globals declared in `genutil.h`, making this effectively a shared service module for the rest of the COBOL front end.

## Risks
- The file is large and stateful; correctness depends on many shared static `tree` temporaries and global `var_decl_*` nodes being initialized consistently elsewhere.
- Bounds checking intentionally degrades to safe fallback values after setting exceptions. That avoids memory faults, but can hide logic mistakes if callers assume the original index/refmod survived unchanged.
- Several fast paths assume literal subscripts or “clean” working-storage references; aliasing, `REDEFINES`, external storage, and intermediate values force more complex paths and are easy regression points.
- Numeric conversion code is storage-format-specific and encoding-aware. Changes to sign handling, stride calculation, or packed-decimal interpretation could silently corrupt runtime values.
- There is a documented TODO in refmod validation: after detecting `start + length` overflow, some earlier offset work is already done, so the repair is partial rather than structurally preventing the invalid path.

## Test/Build Signals
- The file contains explicit performance commentary comparing divide-and-conquer numeric decoding against multiply-accumulate loops, signaling that generated-code quality matters, not just correctness.
- Extensive `gcc_assert`, `gcc_unreachable`, and `cbl_internal_error` usage indicates debug builds are expected to catch structural misuse quickly.
- Presence of debug-only tracing (`REFER`, `hex_dump`, `dbgmsg`, `gg_printf`) suggests maintainers troubleshoot generated trees and runtime data by instrumented compiler runs rather than isolated unit tests.
- The dense switch coverage over `Fld*` kinds and exception modes implies regression testing should exercise storage kinds, signedness, scaling, refmods, ODO, and subscript checking under different dialect/exception configurations.
