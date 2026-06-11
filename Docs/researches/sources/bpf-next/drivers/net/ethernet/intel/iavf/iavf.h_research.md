# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf.h

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf.h`
- Purpose: main internal VF-driver header, defining adapter/VSI/vector state, queue sizing constants, AQ work flags, capability macros, filter/channel bookkeeping, and most cross-file prototypes.
- Important symbols: `struct iavf_adapter` is the central runtime object; `enum iavf_state_t` models the init/reset state machine; `aq_required` flag bits encode pending PF requests; macros like `RSS_PF`, `VLAN_ALLOWED`, `ADV_LINK_SUPPORT`, `QOS_ALLOWED` derive behavior from PF-advertised `virtchnl_vf_resource`.
- Dependencies/config: includes kernel net/TC headers, `virtchnl`, `iavf_type.h`, `iavf_txrx.h`, `iavf_fdir.h`, `iavf_adv_rss.h`, and bitmap helpers; constants such as descriptor limits and hash/LUT sizes are ABI-relevant to PF/VF messages and queue setup.
- Integration role: ties together netdev, AQ messaging, workqueue-driven state transitions, queues/vectors, MAC/VLAN filter state, advanced RSS, ADq/cloud filters, and feature negotiation.
- Risks: `struct iavf_adapter` mixes control-plane state, fast-path ring ownership, and pending-AQ bitfields, so ordering/race assumptions are easy to encode accidentally; many capability macros assume `vf_res` is valid.
- Study notes: understand this header before reading implementation files; it explains how the VF turns PF messages into driver-local feature gates and deferred work items.
