# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_rd.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_rd.c`
- Purpose: debugfs capture of ring/submit state in the freedreno “rd” dump format, both continuous (`rd`) and hang-triggered (`hangrd`).
- Build/config: only active under `CONFIG_DEBUG_FS`; module param `rd_full` toggles full-buffer snapshots instead of mostly command buffers.
- Important symbols: `enum rd_sect_type` defines the dump record types; `struct msm_rd_state` owns a fixed-size circular buffer, waitqueue, and locks; `rd_write_section()` emits typed records.
- Runtime behavior: `rd_open()` resets the FIFO and writes GPU ID / chip ID records; `msm_rd_dump_submit()` serializes an offending or normal submit, emitting metadata, BO GPU addresses, optional buffer contents, and command stream address records.
- VM_BIND awareness: for userspace-managed VMs it walks all VMAs in the VM, skipping `MAP_NULL` regions and honoring `MSM_VMA_DUMP`; non-VM_BIND submits dump `submit->bos[]` and command buffers.
- Integration role: used during normal submit logging and in hang recovery paths (`msm_gpu.c`) to preserve context for offline GPU crash analysis.
- Risks/study notes: ring buffer is tiny (`BUF_SZ 512`) and producer blocks if readers do not drain it; correctness relies on callers holding required locks for VMA traversal and buffer access.
