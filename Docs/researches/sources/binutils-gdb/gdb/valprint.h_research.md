# Research: sources/binutils-gdb/gdb/valprint.h

Source group: `group-000400-bf143c4d1076`
Grouped report: `Docs/researches/groups/group-000400-bf143c4d1076_research.md`

## `sources/binutils-gdb/gdb/valprint.h`
- Purpose: public interface for GDB value-printing facilities and print-option state.
- Important symbols/configuration:
  - `enum val_prettyformat`: tri-state pretty-print policy (`off`, `on`, `use default`).
  - `struct value_print_options`: complete printing policy surface, including pretty formatting, address/symbol printing, object/vtable behavior, truncation limits, formatting letters, raw/summary modes, reference dereference, array indexes, memory tag reporting, and max depth.
  - `PRINT_MAX_CHARS_ELEMENTS`, `PRINT_MAX_CHARS_UNLIMITED`, `get_print_max_chars`: define string-length limit semantics relative to element limit.
  - `generic_val_print_decorations`: language-specific textual decoration bundle for generic printers.
  - Public APIs expose array/scalar formatting, integer base emitters, function-pointer printing, validity/max-depth checks, generic printing, string emission, and higher-level print command helpers.
  - `format_data` captures parsed `print` command modifiers, including count/format/size/tag printing and raw mode.
- Dependencies:
  - Includes only `cli/cli-option.h` directly, but function signatures depend on core GDB types like `value`, `type`, `ui_file`, `gdbarch`, `language_defn`, and `completion_tracker` from transitive includes.
- Integration role:
  - Defines the contract between `valprint.c`, language-specific printers, CLI option parsing, and callers that need consistent rendering behavior.
  - Serves as the stable shape of print configuration passed through expression evaluation and display pipelines.
- Risks:
  - The struct is broad and shared; adding fields changes behavior across many languages/printers.
  - Some comments reveal legacy overlap (`static_field_print` vs `pascal_static_field_print`), suggesting historical layering rather than a unified option model.
- Study notes:
  - Treat `value_print_options` as the authoritative map of user-visible printing behavior.
  - When tracing output behavior, first find the relevant option field here, then inspect how `valprint.c` consumes it.
