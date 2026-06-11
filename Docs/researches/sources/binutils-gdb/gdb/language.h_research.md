# Research: sources/binutils-gdb/gdb/language.h

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/language.h`
- Purpose: primary interface for GDB source-language support, including language modes/settings, per-arch language metadata, pass-by-reference policy, and the `language_defn` virtual interface.
- Important symbols/configuration: enums `range_check`, `array_ordering`, `case_sensitivity`, `macro_expansion`, `language_mode`; `language_arch_info` with bool/string-char and primitive-type support; `language_pass_by_ref_info`; base class `language_defn` with extensive overridable hooks for parsing, printing, symbol lookup/matching, trampolines, arrays/strings, demangling, watch expressions, and macro expansion; RAII helpers `scoped_restore_current_language` and `scoped_switch_to_sym_language_if_auto`.
- Dependencies: exposed across symbol, expression, value/type printing, completion, blocks, frames, and gdbarch-specific type systems.
- Integration role: every language frontend plugs into this contract, while the rest of GDB queries `current_language` or helper wrappers (`language_bool_type`, `language_lookup_primitive_type`, `skip_language_trampoline`, `language_pass_by_reference`) instead of hardcoding language-specific logic.
- Risks: the interface is broad and many defaults are C-oriented; new languages that forget to override matching, array semantics, symbol storage form, or printing hooks may behave plausibly but incorrectly. The `current_language` macro hides lazy initialization behavior, which matters for reentrancy.
- Study notes: `language_arch_info` is the per-OS/ABI escape hatch for builtin/primitive types that may not come from program symbols; `store_sym_names_in_linkage_form_p` is especially important for understanding symbol table storage and lookup strategy.
