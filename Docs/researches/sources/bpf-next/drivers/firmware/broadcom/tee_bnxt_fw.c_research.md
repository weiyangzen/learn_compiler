# Research: sources/bpf-next/drivers/firmware/broadcom/tee_bnxt_fw.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/broadcom/tee_bnxt_fw.c`
- Purpose: OP-TEE client driver and exported API for secure BNXT firmware boot and coredump extraction.
- Important symbols: global `struct tee_bnxt_fw_private pvt_data`, TA command IDs `TA_CMD_BNXT_FASTBOOT` / `TA_CMD_BNXT_COPY_COREDUMP`, argument builder `prepare_args()`, exported entry points `tee_bnxt_fw_load()` and `tee_bnxt_copy_coredump()`, and TEE client probe/remove/shutdown hooks.
- Dependencies/integration: binds to a TEE client device UUID, opens a session to the trusted application, allocates a 4 MiB shared-memory buffer, and exposes helper APIs for other BNXT-side code.
- Risks/study notes: implementation assumes a single global device/session; TA failures are largely collapsed to `-EINVAL`; coredump transfer loops over the shared-memory window and repeatedly maps VA from the SHM object; remove and shutdown duplicate cleanup logic.
