# Research: sources/binutils-gdb/gdb/guile/scm-auto-load.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/guile/scm-auto-load.c`
- Purpose: implements Guile-script auto-load configuration and reporting.
- Important symbols/configuration: boolean `auto_load_guile_scripts`; `gdbscm_auto_load_enabled`; CLI hooks `show_auto_load_guile_scripts`, `info_auto_load_guile_scripts`; initializer `gdbscm_initialize_auto_load`.
- Dependencies: `auto-load.h`, objfile/program-space state, command registration helpers, and `extension_language_guile`.
- Integration role: this is the Guile-specific implementation behind `set/show/info auto-load guile-scripts`, wiring Guile into GDB’s generic auto-load framework.
- Risks: the help text correctly flags security implications for untrusted inferiors; this module only controls the switch, not policy enforcement details.
- Study notes: very small but important for operational behavior, because it is the main user-visible control over automatic execution of Guile code.
