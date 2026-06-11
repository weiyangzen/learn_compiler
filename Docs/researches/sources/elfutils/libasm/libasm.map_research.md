# Research: sources/elfutils/libasm/libasm.map

Source group: `group-004708-830f1d6bb1f6`
Grouped report: `Docs/researches/groups/group-004708-830f1d6bb1f6_research.md`

## `sources/elfutils/libasm/libasm.map`
Purpose: linker version script controlling the exported `libasm.so` ABI. Important symbols/config: version node `ELFUTILS_1.0`, global symbol whitelist, `local: *;`. Dependencies: consumed by the shared-library link recipe in `Makefile.am`. Integration role: the file that decides what remains public versus hidden in the final DSO. Risks/study notes: any symbol added here becomes ABI surface; everything omitted stays internal even if present in objects.
