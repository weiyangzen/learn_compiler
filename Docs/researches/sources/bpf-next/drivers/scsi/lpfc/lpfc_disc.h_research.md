# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_disc.h

Source group: `group-003223-284d1ea7e42c`
Grouped report: `Docs/researches/groups/group-003223-284d1ea7e42c_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_disc.h`
- Purpose: defines discovery-layer work/event types and the `lpfc_nodelist` model used to track remote FC/NVMe endpoints through discovery, login, mapping, recovery, and removal.
- Important symbols/configuration:
  - Discovery constants: `FC_MAX_HOLD_RSCN`, `FC_MAX_NS_RSP`, `FC_MAXLOOP`, `LPFC_DISC_FLOGI_TMO`.
  - Worker/event types: `enum lpfc_work_type`, `struct lpfc_work_evt`, `struct lpfc_fast_path_event`.
  - Core remote-node object: `struct lpfc_nodelist`.
    - Identity/state fields: `nlp_DID`, `nlp_portname`, `nlp_nodename`, `nlp_rpi`, `nlp_state`, `nlp_prev_state`, `nlp_sid`.
    - Capability/type fields: `nlp_type`, `nlp_fc4_type`, `nlp_fcp_info`, `nlp_nvme_info`, `vmid_support`, `fc4_xpt_flags`.
    - Runtime control: `lock`, timers, work events, `kref`, `cmd_pending`, `cmd_qdepth`, `save_flags`, wait queues.
    - Security/session metadata: `struct lpfc_enc_info nlp_enc_info`.
  - Enumerations/bitfields:
    - node roles `NLP_FC_NODE`, `NLP_FABRIC`, `NLP_FCP_TARGET`, `NLP_NVME_TARGET`, etc.;
    - FC4 support `NLP_FC4_FCP`, `NLP_FC4_NVME`;
    - node flags `enum lpfc_nlp_flag`;
    - state machine states `NLP_STE_*`;
    - state machine events `NLP_EVT_*`;
    - transport registration flags `enum lpfc_fc4_xpt_flags`.
- Dependencies:
  - FC transport and service-parameter types (`serv_parm`, `fc_rport`), kernel list/lock/timer/kref/waitqueue primitives, and driver-local forward declarations for `lpfc_hba`, `lpfc_vport`, `lpfc_nvme_rport`.
  - `lpfc_debugfs.c` directly depends on these state/type/flag definitions to render human-readable node lists.
- Integration role:
  - This header is the discovery state-machine schema for the driver. It provides the canonical remote-port object shared across login, PRLI, devloss, NVMe/FCP transport registration, and queue-depth accounting.
  - Debugging and observability code relies on these exact states/flags to explain current fabric topology.
- Risks:
  - `struct lpfc_nodelist` is dense and multi-role; many flags and states can overlap, so consumers must understand combinations rather than single fields.
  - Several values are protocol-visible or transport-significant (`nlp_rpi`, `nlp_sid`, FC4 flags, encryption fields), so stale or inconsistent updates would affect both behavior and diagnostics.
  - Bit-flag enums use positional or literal masks depending on the enum; misuse across callsites would be easy.
- Study notes:
  - The long comments encode the expected discovery lifecycle: PLOGI/ADISC lists, unmapped vs mapped nodes, and transitions on link-up, RSCN, and devloss.
  - `NLP_STE_UNMAPPED_NODE` and `NLP_STE_MAPPED_NODE` are especially important because `lpfc_debugfs_nodelist_data()` treats them as IO-bearing nodes.
  - `nlp_defer_did`, `save_flags`, and `fc4_xpt_flags` are useful fields for understanding deferred operations and transport registration edge cases.
