# Research: sources/bpf-next/drivers/cdx/controller/mcdi.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/mcdi.c`
- Purpose: generic asynchronous/synchronous MCDI command engine used by the CDX controller stack.
- Important symbols: lifecycle `cdx_mcdi_init()` / `cdx_mcdi_finish()`, synchronous RPC `cdx_mcdi_rpc()`, async RPC `cdx_mcdi_rpc_async()`, response handler `cdx_mcdi_process_cmd()`, request sender `cdx_mcdi_send_request()`, state/cleanup helpers around `struct cdx_mcdi_iface` command lists and sequence allocation.
- Dependencies: workqueues, waitqueues, krefs, list management, `linux/cdx/mcdi.h`, protocol macros from `mcdid.h` / `mc_cdx_pcol.h`, transport callbacks from `cdx->mcdi_ops`.
- Integration role: serializes and tracks firmware commands, builds v2-extended MCDI headers, handles timeouts/cancellation, and maps firmware error numbers to Linux errno.
- Risks: single-doorbell/single-sequence scheduling model is delicate; command mode transitions to `MCDI_MODE_FAIL` cancel all outstanding work after timeout; `handle` output in async internal path is unused in the visible code; recovery from reboot/queue-full relies on exact protocol behavior.
- Study notes: the key path is `cdx_mcdi_rpc_sync()` -> async enqueue -> ordered workqueue -> `cdx_mcdi_send_request()` -> rpmsg response -> `cdx_mcdi_process_cmd()` -> `cdx_mcdi_complete_cmd()`.
