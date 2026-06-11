# Research: sources/binutils-gdb/gdb/language.c

Source group: `group-000322-559fcdcbedc1`
Grouped report: `Docs/researches/groups/group-000322-559fcdcbedc1_research.md`

## `sources/binutils-gdb/gdb/language.c`
- Purpose: core language-selection and language-policy manager for GDB: current language tracking, auto/manual switching, range/case settings, primitive/default language behaviors, and command registration.
- Important symbols/configuration: global state `global_current_language`, `expected_language`, `language_mode`, `range_mode`, `case_mode`, `range_check`, `case_sensitivity`, `warn_frame_lang_mismatch`; lazy switching via `lazy_language_setter`; RAII helper `scoped_restore_current_language`; registry `language_defn::languages`; default unknown-language instance `unknown_language_defn`.
- Dependencies: uses frames/symbols/types/values, parser and C-language helpers, varobj, demangling, command registration, filename-language mapping, and per-architecture registry storage via `registry<gdbarch>`.
- Integration role: mediates user-visible `set/show language`, `set/show check range`, `set/show case-sensitive`, frame-language mismatch warnings, and per-architecture language type metadata (`language_gdbarch`, primitive types, string/bool type selection).
- Risks: global mutable language state affects parsing/printing behavior across GDB. Auto mode relies on selected frame language and lazy callbacks, so ordering and exception handling matter. Many default behaviors fall back to C semantics, which is practical but easy to overlook when adding a new language.
- Study notes: the file has two layers: command/state management near the top, and reusable default `language_defn` implementations plus per-arch type metadata near the bottom. `unknown_language` is intentionally error-heavy to surface unsupported operations.
