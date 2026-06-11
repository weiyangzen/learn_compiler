# Research: sources/bpf-next/tools/testing/selftests/bpf/sdt-config.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/sdt-config.h`
- **Purpose:** Generated config knob for `sdt.h`.
- **Key symbols/config:** `_SDT_ASM_SECTION_AUTOGROUP_SUPPORT 1` says assembler supports `?` in `.pushsection`.
- **Dependencies/integration/risk notes:** Affects how static probe note sections are grouped in COMDAT-capable contexts.
