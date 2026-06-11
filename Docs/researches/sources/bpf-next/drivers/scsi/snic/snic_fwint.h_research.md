# Research: sources/bpf-next/drivers/scsi/snic/snic_fwint.h

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_fwint.h`
- Purpose: SNIC host/firmware wire protocol definition for requests, completions, event notifications, command/status enums, and header encode/decode helpers.
- Important symbols/deps: `enum snic_io_type`, `enum snic_io_status`, `struct snic_io_hdr`, `struct snic_host_req`, `struct snic_fw_req`, request/response payload structs, `snic_io_hdr_enc/dec`, and color-bit helpers.
- Risks/study notes: this is ABI-critical; use of `ulong` inside `struct snic_io_hdr` and `struct snic_host_req` makes message layout host-word-size dependent, which matches the driver’s x86_64 focus but is still a portability constraint; `VERIFY_REQ_SZ`/`VERIFY_CMPL_SZ` are empty, so visible compile-time size enforcement is missing here.
