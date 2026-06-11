# Research: sources/binutils-gdb/gdb/rust-lang.h

Source group: `group-000351-2d743f49322b`
Grouped report: `Docs/researches/groups/group-000351-2d743f49322b_research.md`

## `sources/binutils-gdb/gdb/rust-lang.h`
- Purpose: declares the Rust language definition class and Rust-language helper APIs.
- Important symbols:
  - Helpers: `rust_tuple_type_p`, `rust_tuple_struct_type_p`, `rust_crate_for_block`, `rust_last_path_segment`, `rust_slice_type`, `rust_slice_to_array`.
  - `class rust_language : public language_defn`: overrides parsing, symbol lookup, printing, string/array classification, watch expression generation, type printing, and architecture-specific primitive setup.
- Dependencies/integration:
  - Depends on `language.h`, `value.h`, `c-lang.h`, `demangle.h`.
  - `sniff_from_mangled_name` / `demangle_symbol` use `rust_demangle`.
  - `watch_location_expression` emits Rust syntax for a mutable raw-pointer dereference.
- Risks:
  - Public comments already hint at DWARF gaps and synthesized types (`rust_slice_type`).
  - Some behavior is declared here but implemented with heuristics in `rust-lang.c`.
- Study notes: this is the contract that installs Rust as a first-class GDB language, not just a parser/printer add-on.
