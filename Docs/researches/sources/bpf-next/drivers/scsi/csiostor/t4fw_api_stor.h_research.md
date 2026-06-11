# Research: sources/bpf-next/drivers/scsi/csiostor/t4fw_api_stor.h

Source group: `group-003193-8694dd31f1d4`
Grouped report: `Docs/researches/groups/group-003193-8694dd31f1d4_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/t4fw_api_stor.h`
Purpose: storage/FCoE-specific firmware ABI definitions used by the Chelsio driver.

Important symbols/configuration:
- Storage WR opcodes: `FW_SCSI_WRITE_WR`, `FW_SCSI_READ_WR`, `FW_SCSI_CMD_WR`, `FW_SCSI_ABRT_CLS_WR`, etc.
- On-wire/mailbox structures: `fw_scsi_*_wr`, `fw_rdev_wr`, `fw_fcoe_*_cmd`.
- Bitfield macros for encoding/decode of ports, FCFI, VNPI, abort sub-opcodes, and related flags.
- Enumerations for FCoE link state, protocol type, remote-port types, and event causes.

Dependencies:
- Meant to be included by driver code that builds or decodes firmware-facing structures; it does not include behavior itself.

Integration role:
- Defines the binary layout that `csio_scsi.c` and `csio_wr.*` must honor when placing WRs into DMA queues or decoding responses.

Risks:
- This is ABI-critical: field ordering, sizes, and bit shifts must exactly match firmware expectations.
- Drivers cast raw DMA memory directly to these structs, so alignment and endianness correctness are mandatory.

Study notes:
- The SCSI path mainly uses the `fw_scsi_*_wr` structs plus `SCSI_ABORT` / `SCSI_CLOSE`.
- Keep this file in mind when reading the WR builder helpers: most of those functions are filling these exact structs plus appended immediate payloads/SGLs.
