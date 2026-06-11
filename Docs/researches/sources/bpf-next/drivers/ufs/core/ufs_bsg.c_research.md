# Research: sources/bpf-next/drivers/ufs/core/ufs_bsg.c

Source group: `group-003394-28fb31d78547`
Grouped report: `Docs/researches/groups/group-003394-28fb31d78547_research.md`

## `sources/bpf-next/drivers/ufs/core/ufs_bsg.c`
- Purpose: exposes a bsg queue for raw UPIU, UIC, and advanced RPMB commands to userspace.
- Important symbols: `ufs_bsg_request()` dispatches by `msgcode`; `ufs_bsg_alloc_desc_buffer()` handles descriptor payload allocation/copying; `ufs_bsg_exec_advanced_rpmb_req()` validates EHS metadata, maps SG lists, and calls `ufshcd_advanced_rpmb_req_handler()`; `ufs_bsg_probe()/remove()` manage the bsg device node and queue.
- Dependencies: bsg-lib, DMA mapping, SCSI host/device model, raw UPIU/UIC helpers from `ufshcd-priv.h`, and UFS version/device capability checks for advanced RPMB.
- Integration role: low-level escape hatch for management/testing tools that need direct UFS protocol access outside normal block I/O.
- Risks: only successful jobs call `bsg_job_done()` here; callers must handle error completion semantics correctly; descriptor lengths and payload sizes are validated but still user-driven; advanced RPMB path depends on precise request typing and DMA direction selection.
