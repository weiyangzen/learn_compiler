# Research: sources/binutils-gdb/gdb/guile/scm-string.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-string.c`
- Purpose: provides string/charset conversion helpers between Guile and GDB, plus a Scheme-visible `string->argv` utility using GDB’s argument parsing rules.
- Important symbols: `gdbscm_scm_to_string` / `gdbscm_scm_from_string` are no-throw charset-aware converters; `gdbscm_scm_to_host_string` / `gdbscm_scm_from_host_string` specialize to `host_charset()`; `gdbscm_string_to_argv` exposes command-line splitting behavior.
- Dependencies/integration: uses Guile string conversion APIs, GDB charset helpers, and `gdb_argv` from `buildargv.h`. Many other bridge files use the conversion helpers to avoid raw Guile exceptions during encoding work.
- Risks: `gdbscm_scm_string_to_int` uses `atoi` despite the comment requiring a valid integer string, so validation is entirely the caller’s responsibility; non-NUL-terminated outputs from `scm_to_stringn` are an API limitation explicitly preserved here.
- Study notes: “latin1” paths are chosen when the code wants Guile conversions that do not themselves raise exceptions; strict conversion returns a `<gdb:exception>` instead of throwing; `string->argv` returns `SCM_EOL` for empty input.
