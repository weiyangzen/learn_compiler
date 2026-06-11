# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_defs.h

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_admin_defs.h`
- Purpose: base queue descriptor ABI for EFA admin submission/completion/asynchronous/event queues.
- Key symbols/configuration: status enum `efa_admin_aq_completion_status`; common descriptors `efa_admin_aq_common_desc`, `efa_admin_acq_common_desc`, `efa_admin_aenq_common_desc`; queue entries `efa_admin_aq_entry`, `efa_admin_acq_entry`, `efa_admin_aenq_entry`, `efa_admin_eqe`; phase/flag masks.
- Dependencies/integration: forms the low-level queue layout consumed by `efa_com.c` for polling, interrupt completion, AENQ handling, and EQ consumption.
- Risks/study notes: the phase-bit scheme is central, and `efa_com.c` uses memory barriers around it; completion status is coarse and converted later to errno values, so debugging often needs both status and extended status.
