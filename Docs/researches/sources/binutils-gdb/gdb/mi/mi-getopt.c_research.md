# Research: sources/binutils-gdb/gdb/mi/mi-getopt.c

Source group: `group-000329-ae5bd5ed3884`
Grouped report: `Docs/researches/groups/group-000329-ae5bd5ed3884_research.md`

## `sources/binutils-gdb/gdb/mi/mi-getopt.c`
- Purpose: MI-specific option parser with simpler semantics than libc `getopt`.
- Important symbols/config: internal `mi_getopt_1`; public `mi_getopt`, `mi_getopt_allow_unknown`, `mi_valid_noargs`.
- Dependencies: `mi-getopt.h`, generic GDB error/internal_error helpers.
- Integration role: nearly every MI command handler uses this for `-name` style option parsing and `--` handling.
- Risks: only exact option-name matches are recognized; unknown-option handling is split between hard-error and silent-stop variants; `mi_valid_noargs` allows `--` then trailing args as “valid”, which is intentional compatibility behavior.
- Study notes: understanding `oind`/`oarg` flow here makes the command parsers in the rest of `gdb/mi` much easier to read.
