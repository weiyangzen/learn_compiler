# Research: sources/bpf-next/include/linux/nvme-fc-driver.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme-fc-driver.h`
- Purpose: large transport/LLDD contract for NVMe over Fibre Channel, covering host and target roles.
- Important symbols/config: LS request/response structs (`nvmefc_ls_req`, `nvmefc_ls_rsp`), FCP request structs (`nvmefc_fcp_req`, `nvmefc_tgt_fcp_req`), local/remote/target port objects, `nvme_fc_port_template` and `nvmet_fc_target_template`, registration APIs, receive/abort/invalidate-host entrypoints, and `NVME_FC_FEAT_UUID`.
- Dependencies/integration: depends on scatterlists, blk-mq, FC/NVMe transport semantics; this is the ABI boundary between FC low-level drivers and nvme-fc/nvmet-fc transport layers.
- Risks/study notes: ownership/lifetime rules are intricate and heavily documented in comments; many operations are asynchronous and require done-callback completion even after abort or unregister. Structure alignment (`__aligned(sizeof(u64))`) is ABI-relevant.
