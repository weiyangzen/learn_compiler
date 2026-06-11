# Research: sources/binutils-gdb/gdb/cli/cli-option.h

Source group: `group-000289-985783d0fdab`
Grouped report: `Docs/researches/groups/group-000289-985783d0fdab_research.md`

## `sources/binutils-gdb/gdb/cli/cli-option.h`
- Purpose: declares the type-erased option-definition framework used by `cli-option.c`.
- Important symbols: `option_def` stores common metadata and typed accessor union `var_address`; template wrappers like `boolean_option_def`, `flag_option_def`, `uinteger_option_def`, `enum_option_def`, `string_option_def`, `filename_option_def`, and `color_option_def` provide type-safe construction; `option_def_group` pairs an option array with a context pointer; `process_options_mode` defines parse policy.
- Dependencies: uses `var_types`, `literal_def`, `show_value_ftype`, and `command_class` from `command.h`, plus `array_view`, `completion_tracker`, and `ui_file_style::color`.
- Integration role: lets callers declare option tables as static typed objects while runtime code consumes them through the uniform `option_def` interface.
- Risks: `erased_get_var_address` plus function-pointer casting is intentionally type-erased; correctness relies on constructing instances through the provided wrappers. `option_def` subclasses must remain layout-compatible because arrays are passed as `option_def`.
- Study notes: `flag_option_def` is just `var_boolean` with `have_argument = false`; `detail::return_self` enables contextless flag definitions where the context is the boolean itself.
