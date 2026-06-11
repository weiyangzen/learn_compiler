# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc_int.h

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc_int.h`
- Purpose: internal IDC header exposing only the event-send helper and the Intel IIDC RDMA includes needed by ICE code.
- Important symbols: `ice_send_event_to_aux(struct ice_pf *, struct iidc_rdma_event *)`.
- Dependencies: `<linux/net/intel/iidc_rdma.h>` and `<linux/net/intel/iidc_rdma_ice.h>`.
- Integration role: minimal internal declaration boundary to avoid leaking all of `ice_idc.c`.
- Risks/study notes: tiny header; useful mainly to locate the event path into the aux driver.
