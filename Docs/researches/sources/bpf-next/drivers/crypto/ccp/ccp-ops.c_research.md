# Research: sources/bpf-next/drivers/crypto/ccp/ccp-ops.c

Source group: `group-001230-c37028e7b025`
Grouped report: `Docs/researches/groups/group-001230-c37028e7b025_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-ops.c`
- Purpose: core CCP command execution layer. It validates per-engine requests, marshals scatterlists/DMA workareas into hardware-friendly buffers, loads/stores SB slots, and dispatches to `vdata->perform->{aes,xts_aes,des3,sha,rsa,passthru,ecc}` via `ccp_run_cmd()`.
- Important symbols: SG/DM helpers (`ccp_init_sg_workarea`, `ccp_update_sg_workarea`, `ccp_init_dm_workarea`, `ccp_set_dm_area`, reverse-copy helpers), data-path helpers (`ccp_prepare_data`, `ccp_process_data`), SB copy wrappers, and engine entrypoints like `ccp_run_aes_cmd`, `ccp_run_sha_cmd`, `ccp_run_rsa_cmd`. `CCP_NEW_JOBID()` only generates IDs on v3 devices.
- Dependencies/integration: tightly coupled to `struct ccp_cmd_queue`, `struct ccp_cmd`, `struct ccp_op`, DMA APIs, scatterwalk/scatterlist helpers, crypto constants, and device-version-specific `perform` callbacks exposed by CCP vdata. This is the point where generic crypto requests become hardware operations.
- Risks: heavy endianness/SB-layout sensitivity; many code paths rely on exact block-size rounding, in-place SG detection via `sg_virt()`, and manual context packing/unpacking. Reverse-byte helpers use XOR-swap, which is correct here but brittle. Error handling often depends on `cmd_q->cmd_error` side effects from lower layers.
- Study notes: read the common SG/DM preparation helpers first, then one engine path at a time. SHA and GCM paths are the most instructive because they show context restore, multi-phase operations, and finalization/tag handling.
