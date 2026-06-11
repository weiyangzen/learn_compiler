# Research: sources/binutils-gdb/binutils/coffdump.c

Source group: `group-000155-77fd702be1c7`
Grouped report: `Docs/researches/groups/group-000155-77fd702be1c7_research.md`

## `sources/binutils-gdb/binutils/coffdump.c`
- Purpose: CLI test/debug utility that opens a COFF object, runs `coff_grok`, and prints the resulting in-memory type/scope/symbol tree in a readable parenthesized form.
- Important symbols:
  - Formatting helpers: `tab`, `nl`; output walkers `dump_coff_lines`, `dump_coff_type`, `dump_coff_where`, `dump_coff_visible`, `dump_coff_symbol`, `dump_coff_scope`, `dump_coff_sfile`, `dump_coff_section`, `coff_dump`.
  - CLI entry points: `show_usage`, `main`.
  - `atnl` and internal indentation state in `tab` control the unusual Lisp-like printer format.
- Dependencies:
  - Uses `bucomm` for diagnostics/version reporting and `coffgrok.h` data structures.
  - Uses BFD open/format-match APIs and GNU getopt long-option parsing.
  - Internationalization hooks: `setlocale`, `bindtextdomain`, `textdomain`, `_()`.
- Integration role:
  - Consumer/test harness for `coff_grok`; validates how COFF metadata is interpreted by dumping the parsed structure rather than raw binary contents.
  - Useful for regression investigation of COFF parser behavior on malformed inputs.
- Risks:
  - Multiple switch statements `abort()` on unexpected enum values, so parser/printer enum drift would hard-crash.
  - It trusts many `coffgrok` pointers and names to be printable; corrupt-but-accepted trees may still produce unstable output.
  - On ambiguous file formats, behavior depends on BFD matching output from `list_matching_formats`.
- Study notes:
  - The printer reveals the intended semantic model from `coffgrok`: nested scopes, typed symbols, location categories, source-file partitioning, relocations, and per-function line tables.
