# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_hwi.h

Source group: `group-003250-3111ca8bafd4`
Grouped report: `Docs/researches/groups/group-003250-3111ca8bafd4_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_hwi.h`
- **Purpose:** Hardware/MPI ABI header for PM8001: request/response opcodes, packed message layouts, register offsets, status/event enumerations, and reset/doorbell constants.
- **Important symbols/config:** Opcode families `OPC_INB_*` and `OPC_OUB_*`; packed wire structs such as `mpi_msg_hdr`, `ssp_ini_io_start_req`, `sata_start_req`, `smp_req`, `hw_event_resp`, `get_nvm_data_req/resp`, `fw_flash_Update_req/resp`; status/event codes like `HW_EVENT_*`, `IO_*`, `DEVREG_*`; register map macros for MSGU/GST/GSM/SPC reset/BAR shifting.
- **Dependencies:** Included directly by `pm8001_hwi.c`; many structs embed libsas/ATA types (`sas_identify_frame`, `dev_to_host_fis`, `host_to_dev_fis`, `ssp_response_iu`), so it sits at the boundary between firmware ABI and kernel transport-layer types.
- **Integration role:** Defines the binary contract used for all MMIO queue traffic and register programming. `pm8001_hwi.c` fills these packed structs, writes them into inbound queue slots, and decodes outbound queue payloads according to these exact layouts and bitfields.
- **Risks:** This file is highly ABI-sensitive: field order, packing, alignment, and endianness must match firmware exactly. There are duplicate macro definitions (`MBIC_AAP1_ADDR_BASE`, `MBIC_IOP_ADDR_BASE`, `GSM_ADDR_BASE`) and many magic constants with sparse explanation. Because request/response structs are fixed-width and reused in unions, accidental size/layout changes would be catastrophic.
- **Study notes:** This is the protocol/reference map for the whole driver. When reading any handler in `pm8001_hwi.c`, check the corresponding struct and opcode here first; almost every bit manipulation in the `.c` file is unpacking one of these definitions.
