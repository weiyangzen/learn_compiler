# Research: sources/bpf-next/drivers/staging/nvec/nvec-keytable.h

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec-keytable.h`
- Purpose: static keyboard scan-code translation tables for NVEC keyboard events.
- Key symbols: `code_tab_102us`, `extcode_tab_us102`, `code_tabs[]`.
- Dependencies/integration: consumed by `nvec_kbd.c` to map event payload bytes into Linux input `KEY_*` codes for normal and extended event sizes.
- Risks: many entries are `0`, so unmapped firmware scan codes are silently ignored; layout is US 102-key specific and hard-coded.
- Study notes: the table choice is indexed by event “size” (`NVEC_2BYTES`, `NVEC_3BYTES`) rather than an explicit extended-prefix parser.
