# Research: sources/binutils-gdb/gdb/c-lang.h

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/c-lang.h`
- Purpose: declares the public C-language support interface used across parsing, type printing, value printing, and varobj support.
- Important symbols/configuration:
  - `c_string_type_values` / `c_string_type`: compact encoding of string-vs-char and width (`C_STRING`, `C_WIDE_STRING`, `C_CHAR_16`, etc.).
  - Parser entry points: `c_parse`, `c_parse_escape`.
  - Printing/value APIs: `c_print_type`, `c_value_print_inner`, `c_value_print`, `c_printchar`, `c_language_arch_info`.
  - C++-adjacent helpers declared here: `cp_print_class_memberptr`, `cp_print_value_fields`, vtable-name helpers.
  - `c_is_string_type_p`, `c_textual_element_type`, `c_canonicalize_name`.
- Dependencies: includes compile support, `value.h`, enum-flags support, and forward declarations for printer/parser types.
- Integration role: common umbrella header for C-family language implementation across parser, printer, and varobj modules.
- Risks: this header couples C support with several C++ helpers, so include consumers implicitly depend on mixed-language facilities.
- Study notes: `c_string_type_values` is a bit-pattern design, not just an enum list; `C_CHAR` is OR-ed with string-width classes.
