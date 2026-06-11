# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_cmds_defs.h

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_cmds_defs.h`
- Purpose: EFA admin command ABI definitions for creating/destroying/querying/modifying QPs/CQs/EQs/AHs/MRs/PDs/UARs, fetching features/stats, and describing device capabilities.
- Key symbols/configuration: admin opcodes and feature IDs, queue/QP state enums, command/response structs like `efa_admin_create_qp_cmd`, `efa_admin_reg_mr_cmd`, `efa_admin_create_cq_cmd`, `efa_admin_get_feature_resp`, plus bit masks such as `EFA_ADMIN_CREATE_QP_CMD_*` and `EFA_ADMIN_FEATURE_DEVICE_ATTR_DESC_*`.
- Dependencies/integration: the wire contract used by `efa_com.c` and presumably `efa_com_cmd.c`; fields like doorbell offsets, LLQ descriptor offsets, page-size shifts, and feature capability bits drive userspace-visible verbs behavior.
- Risks/study notes: many fields are MBZ/reserved and must stay zero; several commands mix physical and virtual addressing modes, keyed by flags; capability evolution is visible in paired feature descriptors (`QUEUE_ATTR_1` and `_2`) and in the version macros at the top.
