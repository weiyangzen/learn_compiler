# Research: sources/bpf-next/drivers/acpi/acpica/dbinput.c

Source group: `group-001020-30c73c2c3035`
Grouped report: `Docs/researches/groups/group-001020-30c73c2c3035_research.md`

## `sources/bpf-next/drivers/acpi/acpica/dbinput.c`
- Purpose: command-line front-end for the AML debugger: tokenization, help text, command matching, dispatch, and the interactive command loop.
- Important symbols/config: command enum `acpi_ex_debugger_commands`, `acpi_gbl_db_commands[]` with per-command minimum args, `acpi_gbl_db_command_help[]`, tokenizer `acpi_db_get_next_token`, dispatcher `acpi_db_command_dispatch`, and loop `acpi_db_user_commands`.
- Dependencies/integration: routes into nearly every debugger subsystem (`dbcmds`, `dbexec`, display/statistics helpers, disassembler, file I/O, hardware simulation). Command availability is heavily build-gated with `ACPI_APPLICATION`, `ACPI_DISASSEMBLER`, and reduced-hardware conditionals.
- Risks: command matching uses prefix matching against the command table, so abbreviations resolve to the first matching entry in table order. Tokenization is destructive and simple: quoted strings, buffers `(...)`, field units `{...}`, and packages `[...]` are supported, but there is no escape syntax and malformed nesting can bleed through.
- Study notes: this file is the best map of debugger surface area. The help table also reveals intended UX and which commands are debugger-only test hooks versus general namespace/evaluation tools.
