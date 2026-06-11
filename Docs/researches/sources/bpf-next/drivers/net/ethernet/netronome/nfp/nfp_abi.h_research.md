# Research: sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_abi.h

Source group: `group-002605-00f3d1f809ed`
Grouped report: `Docs/researches/groups/group-002605-00f3d1f809ed_research.md`

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_abi.h`
- Purpose: firmware/driver ABI declarations for PF mailbox commands and shared-buffer configuration payloads.
- Important symbols/config: mailbox symbol naming/offsets (`NFP_MBOX_*`, `NFP_MBOX_SYM_NAME`), command enum `nfp_mbox_cmd`, and little-endian payload structs such as `nfp_shared_buf`, `nfp_shared_buf_pool_id`, `nfp_shared_buf_pool_info_get`, and `_set`.
- Integration/risk notes: consumed from `nfp_main.c` and devlink/shared-buffer code; because this is binary ABI material, field sizes, offsets, and endianness are the primary study points.
