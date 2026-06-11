# Research: sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.c`
- Purpose: low-level SEV-TIO implementation for device security management and SPDM bounce handling using PSP SEV commands plus SLA-addressed buffers.
- Important symbols: SLA helpers (`make_sla`, `sla_alloc`, `sla_free`, `sla_buffer_map`, `sla_expand`), SPDM buffer/object helpers (`sla_to_dobj_*`, `dobj_response_init`), command wrappers (`sev_tio_do_cmd`, `sev_tio_continue`, `sev_tio_dev_create/connect/disconnect/reclaim`, `sev_tio_init_locked`).
- Dependencies/integration: depends on SNP page-state APIs (`rmp_make_private`, `snp_reclaim_pages`, `snp_alloc_firmware_page`), generic SEV command execution (`sev_do_cmd`, `__sev_do_cmd_locked`), DOE/SPDM object formats, and `struct tsm_dsm_tio`.
- Risks: memory ownership/state transitions are complex: some SLA buffers are firmware-owned, some host-owned, some vmapped scatter buffers. `spdm_ctrl_alloc()` appears to test `dev_data->dev_ctx` instead of `output` in its allocation failure clause, so careful review of that condition is warranted. Expansion/retry logic depends on firmware return codes.
- Study notes: separate the concepts of SLA addressing, SPDM data-object packaging, and SEV command orchestration; otherwise the file is easy to get lost in.
