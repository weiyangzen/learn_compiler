# Research: sources/bpf-next/drivers/scsi/libfc/fc_frame.c

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_frame.c`
- Purpose: low-level FC frame allocation and CRC verification helpers.
- Important symbols/config:
  - `fc_frame_crc_check()` validates payload CRC for linear frames and clears `FCPHF_CRC_UNCHECKED`.
  - `_fc_frame_alloc()` allocates an `sk_buff` with FC headroom/tailroom and initializes `struct fc_frame`.
  - `fc_frame_alloc_fill()` pads payload to a 4-byte boundary, zero-fills pad bytes, then trims visible length back to payload + FC header.
- Dependencies/integration:
  - Depends on `sk_buff` layout and FC frame accessors from `<scsi/fc_frame.h>`.
  - CRC code is used by `fc_fcp_recv_data()` when data frames arrive with unchecked CRC.
- Integration role:
  - Supplies the basic buffer objects used by libfc request/reply builders across lport/rport/FCP paths.
- Risks:
  - `_fc_frame_alloc()` warns on non-4-byte payload sizes; callers must understand FC alignment requirements.
  - CRC helper assumes linear frame storage.
- Study notes:
  - Small file, but it defines the allocation semantics most of libfc relies on: reserved headroom, in-place header, and optional hidden fill bytes.
