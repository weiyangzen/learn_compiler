# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/queues.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/queues.c`
- Purpose: virtchnl queue/interrupt/bandwidth/quanta management for VFs, including enabling/disabling queues, queue pair configuration, MSI-X mapping, per-queue shapers, and queue-count requests.
- Important symbols: `ice_vc_ena_qs_msg`, `ice_vc_dis_qs_msg`, `ice_vc_cfg_irq_map_msg`, `ice_vc_cfg_q_bw`, `ice_vc_cfg_q_quanta`, `ice_vc_cfg_qs_msg`, `ice_vc_request_qs_msg`; helpers such as `ice_vc_get_max_frame_size`, `ice_vf_vsi_dis_single_txq`, `ice_vf_cfg_q_quanta_profile`.
- Dependencies: virtchnl queue/IRQ config structs, VSI queue-control helpers, rate-limit and quanta register programming, VF state/bitmap helpers from `ice_vf_lib_private.h`, and LAG coordination around queue reconfiguration.
- Integration role: this is the PF-side implementation of many VF virtchnl operations related to datapath resources. It translates VF-relative queue IDs and bitmaps into VSI/ring operations and hardware programming.
- Risks: validation is extensive but partial rollback is imperfect; `ice_vc_cfg_qs_msg` disables queues in reverse on failure, but only for indices it already iterated. Queue-bandwidth/quanta limits depend on both VF admin limits and shared device resources. Bitmap validation uses a fixed `ICE_MAX_RSS_QS_PER_VF` ceiling; callers must respect that rather than actual dynamic queue counts.
- Study notes: there are three different resource-control layers here: ring configuration, interrupt mapping, and scheduler controls (bandwidth/quanta). Also note that a successful queue-count request does not return a response immediately; it triggers a VF reset so resources can be reallocated.
