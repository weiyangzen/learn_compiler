# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sas.h

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_sas.h`
Purpose: packed wire/hardware layout definitions for DDBs, SCBs, SG elements, done-list entries, PHY state, and many timeouts/opcodes. Important symbols are the DDB structs (`asd_ddb_*`), `struct scb` and its opcode families, `struct sg_el`, `struct done_list_struct`, `struct asd_phy`, and sizing constants like `ASD_SCB_SIZE`, `ASD_DDB_SIZE`, and `ASD_EDB_SIZE`. Dependencies are libsas protocol types (`ssp_frame_hdr`, FIS structs, `sas_identify_frame`); integration role is the hardware ABI shared by device initialization, SCB posting, completion handling, and debug dumping. Major risk/study note: the file relies on `__attribute__((packed))` and mixed LE/BE fields, so every offset and endian conversion is correctness-critical; many other files cast directly against these layouts.
