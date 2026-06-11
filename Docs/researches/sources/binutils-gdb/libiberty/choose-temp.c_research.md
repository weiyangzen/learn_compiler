# Research: sources/binutils-gdb/libiberty/choose-temp.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/choose-temp.c`
- Purpose: legacy helper that manufactures a temporary filename prefix/path.
- Important symbols:
  - `choose_temp_base()`.
  - `TEMP_FILE` / `TEMP_FILE_LEN`.
- Dependencies/configuration: depends on `choose_tmpdir()`, `XNEWVEC`, `mktemp`, and `abort`.
- Integration role: backward-compat utility layered atop a temp-directory chooser elsewhere in libiberty.
- Risks:
  - Uses `mktemp`, which is historically unsafe due to race conditions.
  - Aborts if `mktemp` fails rather than returning an error.
- Study notes: comment already marks it as backward-compatibility only and not recommended.
