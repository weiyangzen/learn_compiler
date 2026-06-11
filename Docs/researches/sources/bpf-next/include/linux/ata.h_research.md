# Research: sources/bpf-next/include/linux/ata.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/ata.h`
- Purpose: major libata protocol header: ATA/ATAPI constants, register bits, command opcodes, log pages, cable types, IDENTIFY word indices, PRD layout, and many inline capability decoders.
- Important symbols: enormous enum of ATA constants, `struct ata_bmdma_prd`, helper macros `ata_id_*`, inline feature tests (`ata_id_has_lba48`, `ata_id_has_trim`, etc.), geometry/sector-size helpers, and protocol/status utilities (`ata_ok`, `lba_28_ok`, `lba_48_ok`).
- Dependencies/integration: core contract for libata drivers, transport, error handling, SATAPI, PMP, power management, NCQ, zoned media, trusted computing, and DSM/TRIM support.
- Risks/study notes: this header encodes protocol knowledge from many ATA revisions. Many helpers validate “word N valid” bits before trusting fields; that pattern is essential. Mistakes here propagate widely because most ATA drivers consume these macros directly.
