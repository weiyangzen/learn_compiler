# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.h

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.h`
Purpose: shared interface for SYM firmware templates, offsets, runtime bus-address tables, relocation tags, and firmware descriptors.

Important symbols/configuration: macro families `SYM_GEN_FW_A/B/Z` enumerate exported labels within script sections; `struct sym_fwa_ofs`, `sym_fwb_ofs`, `sym_fwz_ofs` store section-relative offsets; `struct sym_fwa_ba`, `sym_fwb_ba`, `sym_fwz_ba` store runtime bus addresses; `struct sym_fw` is the top-level firmware descriptor; `SYM_FW_ENTRY()` constructs one.

Dependencies/integration: this header connects script template headers (`sym_fw1.h`, `sym_fw2.h`) with relocation/setup code in `sym_fw.c`. It also exposes relocation constants (`RELOC_SOFTC`, `RELOC_LABEL_A`, etc.) and address-generation macros (`HADDR_*`, `RADDR_*`, `SYM_GEN_PADDR_*`) used inside script definitions.

Risks: the interface relies on exact structural alignment between script C structs and emitted instruction arrays. If a script template changes but offset-generation macros or length fields are not updated, relocation and label exports break.

Study notes: this file defines the metamodel of SYM firmware. It is the shortest path to understanding how C code names script labels and how script source refers back into host data structures.
