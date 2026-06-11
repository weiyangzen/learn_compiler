# Research: sources/bpf-next/drivers/target/loopback/tcm_loop.h

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/loopback/tcm_loop.h`
- Purpose: private data-model header for the loopback fabric.
- Important symbols/config: `tcm_loop_cmd` embeds `struct se_cmd` plus `scsi_cmnd` linkage and TMR completion; `tcm_loop_tpg` tracks transport status, protection mode, port count, and active nexus; `tcm_loop_hba` carries protocol ID, emulated WWN, `Scsi_Host`, and an array of `TL_TPGS_PER_HBA` TPGs.
- Dependencies/integration/risk/study: the embedded-struct layout is central to heavy `container_of` use in `tcm_loop.c`; constants like `TL_WWN_ADDR_LEN` and `TL_TPGS_PER_HBA` define the user-visible config namespace limits.
