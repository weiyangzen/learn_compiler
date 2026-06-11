# Research: sources/elfutils/m4/biarch.m4

Source group: `group-004717-d43b9eec0bb4`
Grouped report: `Docs/researches/groups/group-004717-d43b9eec0bb4_research.md`

## `sources/elfutils/m4/biarch.m4`
Autoconf macros to detect and optionally enable biarch test builds. They probe a working 32-bit compiler flag (`-m32`/`-m31`), infer whether the host is 64-bit, construct an alternate-arch compiler command, optionally force biarch testing, and expose an Automake `BIARCH` conditional. This is build/test infrastructure relevant to cross-ABI validation.
