# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_l2.h

Source group: `group-002618-ce53437fafb0`
Grouped report: `Docs/researches/groups/group-002618-ce53437fafb0_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_l2.h`
- Purpose: declarations and data-model header for the Ethernet/L2 control path.
- Important symbols/configuration:
  - RSS/TPA config structs: `qed_rss_params`, `qed_sge_tpa_params`.
  - Filter enums/structs: `qed_filter_opcode`, `qed_filter_ucast_type`, `qed_filter_ucast`, `qed_filter_mcast`, `qed_filter_accept_flags`.
  - Vport control structs: `qed_sp_vport_start_params`, `qed_sp_vport_update_params`, `qed_arfs_config_params`.
  - Queue identity model: `qed_queue_cid_params`, `qed_queue_cid_vf_params`, `qed_queue_cid`, with `QED_QCID_LEGACY_VF_*` flags and `QED_QUEUE_CID_SELF`.
  - Declared APIs cover queue stop/start ramrods, vport control, stats, coalescing, filter programming support, and queue-CID allocation helpers.
- Dependencies:
  - Includes QED core/HW/SP headers and `linux/qed/qed_eth_if.h`, exposing the cross-layer API types used in `qed_l2.c`.
- Integration role:
  - Defines the firmware-facing control structures that Ethernet personality code and consumers share.
  - Encodes PF/VF queue identity differences in `qed_queue_cid`, which is central to queue lifecycle functions.
- Risks:
  - `qed_queue_cid` combines relative IDs, absolute IDs, ownership, VF metadata, and usage-index state; callers must preserve it until queue stop/release.
  - Filter flag combinations are compact bitfields; invalid combinations are possible if callers do not follow the documented semantics.
- Study notes:
  - This header is the map for `qed_l2.c`: most large functions there are just marshalling one of these structs into a ramrod.
  - Pay special attention to `qed_queue_cid`; it is the handle returned to most queue-management callers and carries the translation state needed later.
