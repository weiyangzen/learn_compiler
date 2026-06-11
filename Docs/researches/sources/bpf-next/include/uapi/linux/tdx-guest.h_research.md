# Research: sources/bpf-next/include/uapi/linux/tdx-guest.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tdx-guest.h`
Purpose: ioctl ABI for Intel TDX guest attestation report retrieval. Important symbols: fixed report/reportdata lengths, `struct tdx_report_req`, and `TDX_CMD_GET_REPORT0`; depends on `<linux/ioctl.h>` and `<linux/types.h>`. Integration role: userspace passes nonce-like report data and receives a 1024-byte TDREPORT buffer. Risks/study: buffer sizes are fixed by the TDCALL interface, so callers must treat them as exact protocol constants.
