# Research: sources/elfutils/backends/ia64_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ia64_reloc.def`
Purpose: IA-64 relocation manifest for generated relocation hooks. Important config: dense coverage of direct, GP-relative, PC-relative, function-pointer, segment/section-relative, and TLS relocations, plus `NO_RELATIVE_RELOC 1`. Integration role: feeds common relocation-name/check generation; risk/study note: `NO_RELATIVE_RELOC` changes generic behavior, so this file is part of backend policy, not just naming.
