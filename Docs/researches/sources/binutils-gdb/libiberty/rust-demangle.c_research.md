# Research: sources/binutils-gdb/libiberty/rust-demangle.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/rust-demangle.c`
- Purpose: libiberty Rust symbol demangler supporting legacy `_ZN...E` and v0 `_R...` encodings, exposed via `rust_demangle_callback` and `rust_demangle`.
- Important symbols: `struct rust_demangler` carries parser state, callback output, version, recursion limit, and lifetime depth; parsing helpers include `parse_integer_62`, `parse_ident`, `parse_hex_nibbles`; main printers/parsers are `print_ident`, `demangle_path`, `demangle_type`, `demangle_const`, `demangle_dyn_trait`.
- Dependencies/integration: uses `safe-ctype.h` character macros, `demangle.h` callback ABI, and `libiberty.h`; integrates as the Rust-specific demangler backend for libiberty clients.
- Risks/study notes: explicit recursion limiting and lifetime-count cap mitigate hostile symbols; backreferences (`B`) and punycode decoding make control flow nontrivial; legacy escape handling is intentionally permissive on unknown escapes; dynamic allocation is localized to punycode output and final growable buffer.
