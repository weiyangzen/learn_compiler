# Research: sources/bpf-next/drivers/scsi/snic/snic_io.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_io.c`
- Purpose: low-level work-queue submission/completion handling, request-object allocation/free, untagged-request tracking, and descriptor debug dumping.
- Important symbols/deps: `snic_wq_cmpl_handler`, `snic_queue_wq_desc`, `snic_req_init/free`, `snic_handle_untagged_req`, `snic_free_all_untagged_reqs`, `snic_release_untagged_req`, `snic_pci_unmap_rsp_buf`; depends on vNIC WQ/CQ services, mempools, DMA mapping, and SNIC stats/tracing.
- Risks/study notes: multiqueue is explicitly unimplemented (`BUILD_BUG_ON(SNIC_WQ_MAX > 1)` and shared `fw.actv_reqs` accounting); untagged-request freeing has special `in_remove` behavior that relies on global cleanup; debug decode paths assume valid context pointers in descriptors.
