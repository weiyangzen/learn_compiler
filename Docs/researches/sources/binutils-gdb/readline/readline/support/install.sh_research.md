# Research: sources/binutils-gdb/readline/readline/support/install.sh

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/support/install.sh`
- Purpose: portable Bourne-shell install script for files and directories, compatible with BSD-style `install`.
- Important symbols/config: environment-overridable tool vars (`MVPROG`, `CPPROG`, `CHMODPROG`, etc.); options `-c`, `-d`, `-m`, `-o`, `-g`, `-s`, `-t=`, `-b=`.
- Dependencies: standard POSIX shell tools plus `sed`, `basename`, filesystem commands.
- Integration role: build/install helper script used during packaging or staged installs when system `install` is unavailable or unsuitable.
- Risks: very old-shell style, minimal quoting, and path handling with whitespace is weak; temp file naming `#inst.$$#` is predictable; option parsing is hand-rolled.
- Study notes: not Readline-specific logic, but relevant for understanding repository-supplied build/install tooling.
