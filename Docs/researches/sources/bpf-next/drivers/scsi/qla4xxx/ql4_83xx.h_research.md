# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_83xx.h`
- Purpose: 83xx/8042 hardware register map, flash/IDC/reset-template constants, and template/minidump data structures.
- Important symbols/config: direct/indirect register addresses (`QLA83XX_*`), reset-template opcodes, `struct qla4_83xx_reset_template_hdr`, `struct qla4_83xx_reset_entry_hdr`, `struct qla4_83xx_reset_template`, and minidump/PEX-DMA entry structs.
- Dependencies: consumed by `ql4_83xx.c` and broader qla4xxx code; relies on `struct qla8xxx_minidump_entry_hdr` from other headers not shown here.
- Integration role: defines the binary schema for reset templates read from flash and the register constants used by 83xx-specific control flows.
- Risks: this is ABI-like hardware contract data; packed structs and address constants must match firmware/hardware exactly.
- Study notes: the reset-template structs directly explain the parser in `ql4_83xx.c`; treat them as a tiny bytecode format.
