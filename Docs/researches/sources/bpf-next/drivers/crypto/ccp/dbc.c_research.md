# Research: sources/bpf-next/drivers/crypto/ccp/dbc.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/dbc.c`
- Purpose: userspace-facing Dynamic Boost Control support over PSP, exposing `/dev/dbc` and translating ioctls into PSP mailbox or platform-access commands.
- Important symbols: `error_codes[]` maps PSP status codes to Linux errno; `send_dbc_cmd()` selects extended mailbox vs platform access and remaps `-EIO` based on `*dbc_dev->result`; `dbc_ioctl()` handles `DBCIOCNONCE`, `DBCIOCUID`, and `DBCIOCPARAM`.
- Dependencies/integration: depends on `psp_get_master_device()`, `psp_extended_mailbox_cmd()`, `psp_send_platform_access_msg()`, `uapi/linux/psp-dbc.h`, and the mailbox layout abstracted by `struct psp_dbc_device`. `dbc_dev_init()` probes availability by issuing `GET_NONCE`.
- Risks: ioctl paths use a shared mailbox buffer guarded by `ioctl_mutex`; correctness depends on `payload_size/result/payload` pointers being set to the right header flavor. Unsupported parameter indices fall through to `-EINVAL`.
- Study notes: compare `send_dbc_cmd_thru_ext()` vs `send_dbc_cmd_thru_pa()` to see how the same payload structure is multiplexed across two PSP transport mechanisms.
