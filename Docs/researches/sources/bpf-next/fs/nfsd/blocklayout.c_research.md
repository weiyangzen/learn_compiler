# Research: sources/bpf-next/fs/nfsd/blocklayout.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/blocklayout.c`
- Purpose: NFSD pNFS block/SCSI layout backend. It maps files to storage extents, encodes GETDEVICEINFO/LAYOUTGET responses, handles LAYOUTCOMMIT, and for SCSI layouts fences misbehaving clients with persistent reservations.
- Important symbols/configuration: `nfsd4_block_map_extent`, `nfsd4_block_proc_layoutget`, and `nfsd4_block_commit_blocks` are the core block helpers; `bl_layout_ops` and `scsi_layout_ops` publish layout driver ops; SCSI-specific helpers manage per-client fence state (`cl_dev_fences`, `NFSD_MDS_PR_FENCED`, `nfsd4_scsi_fence_client`) and PR keys derived from client IDs.
- Dependencies/integration: Uses exportfs block mapping/commit hooks, iomap, grace-period checks, block device PR ops, deviceid helpers, NFSv4 compound/layout structures, and server tracepoints.
- Risks/study notes: Alignment and `lg_maxcount` checks are strict and protocol-driven. The SCSI fence path is subtle: it distinguishes transport/local errors from cases where the PR preempt may already have taken effect, to avoid infinite retry loops.
