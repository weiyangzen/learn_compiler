# Research: sources/bpf-next/drivers/fwctl/pds/main.c

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/fwctl/pds/main.c`
Purpose: PDS fwctl backend that discovers firmware RPC endpoints/operations via adminq, caches operation metadata, and issues indirect DMA-backed RPCs for userspace.

Important symbols: `struct pdsfc_dev` stores fwctl device, PDS aux device, cached identity, root endpoint list, and per-endpoint cached operation lists. `pdsfc_identify()` queries firmware limits; `pdsfc_get_endpoints()` and `pdsfc_get_operations()` fetch query pages and remap firmware scope enums into `fwctl_rpc_scope`; `pdsfc_validate_rpc()` enforces endpoint/op existence plus max request/response sizes; `pdsfc_fw_rpc()` maps user payloads for DMA, sends `PDS_FWCTL_CMD_RPC`, and copies response payload back to user memory.

Dependencies/integration: depends on PDS adminq interfaces, DMA mapping helpers, PDS fwctl UAPI structs, and fwctl core. It binds an auxiliary device named `PDS_CORE_DRV_NAME "." PDS_DEV_TYPE_FWCTL_STR`.

Risks/study notes: `pdsfc_info()` allocates and fills `struct fwctl_info_pds` but never assigns `*length`, which looks like an ABI bug relative to the core’s expectations. `pdsfc_fw_rpc()` assumes the fwctl core passed it a kernel copy of the ioctl payload, yet it still dereferences embedded user pointers with `memdup_user()`/`copy_to_user()`, so the vendor ABI is a mixed inline-plus-pointer contract rather than flat input/output buffers. Endpoint operation cache fill errors collapse to `-ENOMEM` even when `pdsfc_get_operations()` may return other errors.
