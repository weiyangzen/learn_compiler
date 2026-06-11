# Research: sources/bpf-next/drivers/crypto/ccp/platform-access.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/platform-access.c`
- Purpose: implements PSP platform-access mailbox and doorbell transports, including readiness polling, command submission, and status decoding.
- Important symbols: `wait_cmd()` polls for `PSP_CMDRESP_RESP`; `psp_send_platform_access_msg()` writes request-buffer physical addresses, triggers a command, validates the mailbox still points at the same request, and maps firmware status to `req->header.status`; `psp_ring_platform_doorbell()` handles the simpler doorbell path.
- Dependencies/integration: depends on master PSP discovery, hardware register offsets in `platform_access_vdata`, `struct psp_request`, and two mutexes in `psp_platform_access_device`. Exported helpers are reused by DBC and HSTI.
- Risks: concurrent access is serialized per transport, but success depends on firmware honoring the same request-buffer address. Returning `-EIO` for any nonzero status pushes detailed interpretation to callers.
- Study notes: this file is the generic PSP transport layer for newer platform-management features; read it before DBC/HSTI.
