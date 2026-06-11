# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/version.def

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/version.def`
Purpose: Windows module-definition file for version DLL exports. Key symbols/config: `LIBRARY VERSION.dll` and a list of `GetFileVersionInfo*`, `VerFindFile*`, `VerInstallFile*`, `VerLanguageName*`, `VerQueryValue*` exports with ordinals embedded in names. Integration: tests DEF parsing/export generation. Risks/study: names intentionally resemble Win32 API exports but are suffixed.
