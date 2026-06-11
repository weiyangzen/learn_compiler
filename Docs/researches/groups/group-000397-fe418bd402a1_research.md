## `sources/binutils-gdb/gdb/tui/tui-winsource.c`
Implements the runtime behavior of source/disassembly TUI windows: locating `main`, copying/rendering styled source lines, pad-backed horizontal scrolling, breakpoint/execution markers, and refresh/refill paths. Key entry points are `tui_display_main`, `tui_update_source_windows_with_addr/line`, `tui_copy_source_line`, and `tui_source_window_base` methods like `update_source_window*`, `show_source_content`, `validate_scroll_offsets`, `update_breakpoint_info`, and `update_exec_info`; dependencies span symtabs/frames/breakpoints plus curses/TUI helpers, and the main risks are pad allocation failure, subtle ANSI-skip width accounting, and redraw churn when style or breakpoint state changes.

## `sources/binutils-gdb/gdb/tui/tui-winsource.h`
Declares the common abstraction for “source-like” TUI windows and the data model for displayed lines. Important pieces are `tui_line_or_address`, breakpoint flag enums plus `DEF_ENUM_FLAGS_TYPE`, `tui_source_element`, abstract base `tui_source_window_base`, and the `tui_source_windows` iterator/range adapter over `tui_windows`; integration is via subclasses supplying `set_contents`, `maybe_update`, `location_matches_p`, etc., and study should focus on the scroll/pad invariants and ownership/lifetime assumptions around observer registration and curses pads.

## `sources/binutils-gdb/gdb/tui/tui.c`
Owns TUI mode lifecycle and readline integration: activation/deactivation, deferred ncurses setup, keymap installation, single-key command dispatch, and layout/window switching commands. Central globals are `debug_tui`, `tui_active`, `tui_finish_init`, `tui_current_key_mode`, and `tui_commands`; dependencies include readline, curses, interpreters, terminal state, TUI layout/status/window modules, and the main risks are terminal-state mismatches, exception handling inside readline callbacks, and activation constraints when not running under the TUI interpreter or a capable terminal.

## `sources/binutils-gdb/gdb/tui/tui.h`
Small public header for TUI state and entry points. It exposes debug macros, `tui_win_type`, activation/status APIs (`tui_enable`, `tui_disable`, `tui_is_window_visible`, `tui_show_assembly`, `tui_get_command_dimension`), and key-mode state; integration role is as the narrow external contract for other GDB subsystems, with low direct risk beyond global-state coupling.

## `sources/binutils-gdb/gdb/type-codes.def`
Macro-driven registry of GDB type codes, meant to be included by code that defines `OP(...)`. It enumerates core ABI/language-relevant categories like pointers, arrays, structs/unions, refs, member pointers, fixed point, internal functions, namelists, etc.; integration is purely generative, and study should note the comments describing semantic/ABI assumptions such as column-major arrays and Itanium-style member-pointer representation.

## `sources/binutils-gdb/gdb/type-stack.c`
Implements parser-side assembly of compound types from a stack of “type pieces” and qualifiers. `type_stack::insert`, `follow_type_instance_flags`, and `follow_types` translate stack entries into concrete `type *`s via `lookup_pointer_type`, `lookup_array_range_type`, `lookup_function_type_with_arguments`, `make_cv_type`, `make_type_with_address_space`, `make_restrict_type`, and `make_atomic_type`; risks are qualifier ordering subtleties, payload/pop protocol correctness, and FIXME-noted allocation/lifetime issues for synthesized types.

## `sources/binutils-gdb/gdb/type-stack.h`
Declares the `type_stack` container used by parsers to build nested type expressions. Important symbols are `enum type_pieces`, `union type_stack_elt`, push/pop helpers for payload-bearing entries, `insert` overloads, `append`, `follow_type_instance_flags`, and `follow_types`; integration depends on disciplined LIFO/payload usage, and the main study point is how the API prevents partially-popped invalid states by leaving payload-bearing tags on the stack until a matching `pop_*` call.

## `sources/binutils-gdb/gdb/typeprint.c`
Provides language-independent front-end logic for `ptype`/`whatis`, typedef lookup caching, offset/padding display, scalar type printing, and related CLI settings. Key pieces are `type_print_raw_options`, `default_ptype_flags`, `print_offset_data`, `typedef_hash_table`, `whatis_exp`, `print_type_scalar`, and the `INIT_GDB_FILE(typeprint)` command registration; dependencies include language hooks, RTTI/value inspection, extension-language type printers, styling, and CLI command machinery, while risks center on dynamic-type handling, recursive typedef/type-printer interactions, and format-flag behavior changes.

## `sources/binutils-gdb/gdb/typeprint.h`
Declares the reusable API and state for type printing. `type_print_options` configures raw/typedef/method/offset behavior, `print_offset_data` encapsulates pahole-like offset emission, and `typedef_hash_table` holds typedef-name caches keyed by type equivalence; integration is with language printers and extension-language printers, and the main subtlety is that hashing/equality intentionally strip typedef layers via `check_typedef`/`types_equal`.

## `sources/binutils-gdb/gdb/ui-file.c`
Implements the concrete stream backends behind GDB’s abstract `ui_file` interface: null sink, string sink, stdio-backed streams, stderr-flushing behavior, escape buffering/filtering wrappers, timestamping, and tab expansion. Important functions are `ui_file::printf/vprintf/putstr/putstrn/printchar`, `stdio_file::{open,read,write,puts}`, template bodies for `escape_buffering_file` and `no_terminal_escape_file`, plus `timestamped_file::write`; dependencies include `cli_ui_out`, ANSI escape parsing, host console hooks, and async-safety concerns, with risks around partial escape buffering, ignored stdio write failures, and signal-handler constraints.

## `sources/binutils-gdb/gdb/ui-file.h`
Defines the `ui_file` abstraction and all concrete/wrapper stream classes used across GDB output paths. Major types are `ui_file`, `null_file`, `string_file`, `stdio_file`, `stderr_file`, `escape_buffering_file`, `no_terminal_escape_file`, `wrapped_file`, `timestamped_file`, and `tab_expansion_file`; integration role is foundational I/O plumbing, and study should focus on which methods are virtual contracts versus convenience wrappers and on ownership semantics (`ui_file_up`, `stdio_file_up`, wrapped owning vs non-owning streams).

## `sources/binutils-gdb/gdb/ui-out.c`
Implements structured output generation (`ui_out`) for tuples, lists, tables, fields, and styled messages. Internal helpers `ui_out_hdr`, `ui_out_level`, and `ui_out_table` track nesting and table state, while `ui_out` methods like `table_begin/body/end`, `begin/end`, `field_*`, `vmessage`, and `verify_field` enforce ordering and formatting rules; integration spans CLI/MI builders and `ui_file_style`, and risks are invariant violations that trigger `internal_error`, especially around table-body sequencing and field/header alignment.

## `sources/binutils-gdb/gdb/ui-out.h`
Declares the structured output interface used by CLI/MI emitters. Important API includes `ui_align`, `ui_out_flag`, `ui_out_type`, `%pF`/`%p[`/`%ps` helper structs (`signed_field_s`, `string_field_s`, `styled_string_s`), the abstract `ui_out` base, and RAII helpers like `ui_out_emit_tuple`, `ui_out_emit_list`, `ui_out_emit_table`, and `ui_out_redirect_pop`; study should note that formatting and style escape support are abstracted behind subclass hooks, while field-position validation is centralized in the base class.

## `sources/binutils-gdb/gdb/ui-style.c`
Implements ANSI style/color parsing, ANSI emission, palette approximation, and terminal color-capability detection. Core logic lives in `ui_file_style::color::{append_ansi,to_ansi,to_string,get_rgb,approximate}`, `ui_file_style::to_ansi`, `ui_file_style::parse`, `examine_ansi_escape`, and `colorsupport`; dependencies are regex parsing, curses color count, and environment variables like `COLORTERM`, and the main risks are partial-escape handling, palette approximation fidelity, and terminal capability assumptions.

## `sources/binutils-gdb/gdb/ui-style.h`
Defines the style/color model shared by `ui_file` and `ui_out`. It introduces `color_space`, `rgb_color`, `ui_file_style`, nested `ui_file_style::color`, and the ANSI escape inspection API (`ansi_escape_result`, `examine_ansi_escape`, `skip_ansi_escape`); integration is broad across styled CLI output and TUI escape handling, and study should pay attention to the distinction between indexed/basic/direct colors and the validity/range checks enforced in constructors.

## `sources/binutils-gdb/gdb/ui.c`
Implements multi-UI management for GDB: UI object construction/destruction, stdin event dispatch, per-UI stream setup, and the `new-ui` command for spawning another interpreter on another terminal. Key symbols are globals `main_ui/current_ui/ui_list`, `ui::register_file_handler`, `stdin_event_handler`, `open_terminal_stream`, and `new_ui_command`; dependencies include the event loop, interpreter framework, pager/logging streams, and top-level command flow, with risks around descriptor lifetime, switching `current_ui` during async events, and cleanup when a secondary UI input dies.

## `sources/binutils-gdb/gdb/ui.h`
Declares the `ui` object model that packages per-interface readline/interpreter state, stdio/ui_file streams, prompt state, and event-loop registration. Important pieces are `prompt_state`, global UI pointers/lists, the `ui` struct fields, passthrough `ui_file` adapters bound to `current_ui`, and iteration helpers `SWITCH_THRU_ALL_UIS` / `all_uis`; integration role is central runtime state for all frontends, and the biggest study point is how “global-looking” stream access is actually current-UI-indirected.

## `sources/binutils-gdb/gdb/unittests/array-view-selftests.c`
Compile-time and runtime selftests for `gdb::array_view`, covering triviality traits, implicit conversions, anti-slicing rules, construction from arrays/vectors/elements/pointer ranges, iteration, slicing, and the `copy` helper. Important test helpers are `check_convertible`, `no_slicing::*`, `check_container_view`, `check_ptr_size_ctor*`, `check_ptr_ptr_*`, `run_copy_test`, and `foo`; integration is through `selftests::register_test`, and these tests are valuable as executable API documentation for constness, overlap-copy semantics, and constructor overload selection.

## `sources/binutils-gdb/gdb/unittests/child-path-selftests.c`
Very small regression test for `child_path` path-prefix logic. It checks success/failure cases for slash normalization and exact-prefix rejection via `child_path_check` and registers a single `child_path` selftest; the main study note is that expected semantics are strict parent/child matching, not mere string prefix matching.

## `sources/binutils-gdb/gdb/unittests/cli-utils-selftests.c`
Tests `number_or_range_parser` behavior from `cli-utils.c`. It validates plain numbers, ranges, trailing tokens, negative-number errors, and `-whatever` non-number handling; integration is straightforward selftest registration, and the interesting risk surface is parser token-state correctness after exceptions.

## `sources/binutils-gdb/gdb/unittests/command-def-selftests.c`
Meta-tests GDB’s command tree rather than user-facing algorithms: help-doc invariants, command-list structural uniqueness/prefix consistency, and a cap on “essential” commands. Important helpers are `check_doc`, `traverse_command_structure`, and the three registered tests; integration depends on live command metadata (`cmdlist`, subcommand lists, prefix pointers), and these tests guard maintenance drift in documentation and command registration structure.

## `sources/binutils-gdb/gdb/unittests/common-utils-selftests.c`
Tests formatted string helpers such as `string_printf`, `string_vprintf`, `string_appendf`, and `string_vappendf`. The suite emphasizes basic formatting correctness plus very large-string handling and shared helper reuse (`test_format_func`, `test_appendf_func`); its integration role is low-level utility validation, useful because these helpers feed many diagnostics and string-building paths.

## `sources/binutils-gdb/gdb/unittests/copy_bitwise-selftests.c`
Exhaustive selftest for `copy_bitwise`, verifying arbitrary bit-offset/length copies under both LSB0 and MSB0 numbering. `bits_to_str`, `check_copy_bitwise`, and `copy_bitwise_tests` build expected bitstrings and compare them against actual transformed buffers across a broad search space; this is ABI/data-layout relevant because it exercises low-level bitfield movement logic where off-by-one and endian-numbering bugs are easy.

## `sources/binutils-gdb/gdb/unittests/enum-flags-selftests.c`
Comprehensive compile-time and runtime tests for the `DEF_ENUM_FLAGS_TYPE` facility and generated operator semantics. It uses `CHECK_VALID_EXPR`-style compile checks to prove type-safety across raw enums, flags enums, ints, comparisons, deleted operators, ternary expressions, and then runtime checks for stringification and basic operations; integration is important because `enum_flags` is used widely for strongly-typed bitmasks, and these tests document the intended “stronger than raw enum” API boundaries.


