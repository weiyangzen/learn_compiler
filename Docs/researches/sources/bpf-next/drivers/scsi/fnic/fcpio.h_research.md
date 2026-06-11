# Research: sources/bpf-next/drivers/scsi/fnic/fcpio.h

Source group: `group-003202-2dd4e697b37f`
Grouped report: `Docs/researches/groups/group-003202-2dd4e697b37f_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fcpio.h`
Primary protocol/ABI header for host-driver to firmware communication, defining request/response opcodes, status codes, headers, message bodies, and fixed wire sizes.

- Purpose: formalizes the FCP I/O mailbox/message interface between FNIC host driver and firmware.
- Important symbols: `enum fcpio_type`, `enum fcpio_status`, `struct fcpio_tag`, `struct fcpio_header`, request/response payload structs, `struct fcpio_host_req` fixed at 128 bytes, `struct fcpio_fw_req` fixed at 64 bytes.
- Configuration/ABI details: explicit host exchange/sequence ID ranges, command sizes (`CDB_16`, `CDB_32`), LUN length, and message unions sized by `FCPIO_HOST_REQ_LEN`/`FCPIO_FW_REQ_LEN`.
- Helper routines: tag/header encode/decode helpers and `fcpio_color_enc/dec()` for the producer/consumer color bit; `fcpio_color_dec()` uses `rmb()` because hardware writes the color bit last.
- Dependencies: Linux Ethernet constants, memory barrier semantics, and upper-layer FNIC code that populates/scans these fixed layouts.
- Integration role: sits at the firmware boundary for SCSI initiator commands, target-mode exchanges, resets, FLOGI registration, echo, and lunmap operations.
- Risks: struct packing is implicit rather than asserted with `BUILD_BUG_ON`; layout drift would be catastrophic. Endianness is also largely “native field” style, so the expected CPU/firmware contract matters.
- Study notes: the unionized request objects are effectively a binary protocol schema. When tracing runtime behavior, follow `hdr.type`, `hdr.status`, and `tag` first.
