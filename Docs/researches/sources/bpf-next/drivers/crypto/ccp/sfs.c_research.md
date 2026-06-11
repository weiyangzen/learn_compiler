# Research: sources/bpf-next/drivers/crypto/ccp/sfs.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sfs.c`
- Purpose: exposes Seamless Firmware Servicing via `/dev/sfs`, using the PSP extended mailbox and a preallocated 2 MiB HV-fixed command buffer.
- Important symbols: `send_sfs_cmd()`, `send_sfs_get_fw_versions()`, `send_sfs_update_package()`, `sfs_ioctl()`, `sfs_dev_init()`. `SFS_MAX_PAYLOAD_SIZE` and fixed 2 MiB command buffer sizing are hard limits.
- Dependencies/integration: depends on `psp_extended_mailbox_cmd()`, SNP HV-fixed page allocator (`snp_alloc_hv_fixed_pages()`), memory-attribute switching (`set_memory_uc/wb`), firmware loading, and SFS UAPI types.
- Risks: command buffer must stay uncacheable and HV-fixed; cleanup correctness matters. Update payload names are sanitized only by requiring NUL termination before building `"amd/%s"`. Package size must fit the preallocated buffer.
- Study notes: this is a good example of a PSP feature that requires special memory attributes and a fixed physical layout rather than transient kmalloc buffers.
