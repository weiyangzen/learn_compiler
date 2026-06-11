# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_defs.h

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_defs.h`
Purpose: low-level hardware and script-definition header for SYM53C8XX-family chips. It defines chip feature bits, MMIO register layout, and the embedded SCRIPTS instruction DSL used by the firmware blobs.

Important symbols/configuration: `struct sym_chip` describes per-chip capabilities via `FE_*` feature flags; `struct sym_reg` models the controller register block; a large macro set (`SCR_*`, `REG()`, `MASK()`, `IFTRUE()`, `WHEN()`, etc.) encodes SCRIPTS opcodes, relocations, phases, messages, and statuses.

Dependencies/integration: consumed by firmware headers/sources (`sym_fw.h`, `sym_fw.c`, `sym_fw1.h`) and likely core driver code not shown. The macros bridge C structs and the script processor’s instruction format, making this effectively an ABI definition between host code and on-chip microcode.

Risks: correctness depends on exact register offsets, bit encodings, and endianness assumptions. The SCRIPTS DSL is macro-heavy and opaque; small changes can silently alter firmware encoding. Many conditionals reference optional target-role support not shown here.

Study notes: this is the key glossary for the SYM driver. Understand `struct sym_reg`, relocation markers, and `SCR_*` instruction forms before reading firmware generation code.
