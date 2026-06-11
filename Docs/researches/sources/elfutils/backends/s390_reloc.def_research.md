# Research: sources/elfutils/backends/s390_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_reloc.def`
Purpose: s390 relocation manifest. Important config: classic direct/PC/GOT/PLT forms, 64-bit variants, GOTPLT/GOTENT families, extensive TLS relocations, and 20-bit forms. Integration role: relocation naming/validation generation for s390. Risk/study note: several entries are marked valid in `REL|EXEC|DYN`, so consumers should not assume a strict separation between static and runtime forms.
