# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_v3d.c

Source group: `group-001821-8103c694ff4e`
Grouped report: `Docs/researches/groups/group-001821-8103c694ff4e_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_v3d.c`
- Purpose: binds the V3D block, manages runtime PM, IRQ/debugfs exposure, and owns the shared tile-binning memory allocator used by VC4 job submission.
- Important symbols/deps: `vc4_v3d_pm_get/put`, `vc4_v3d_get_bin_slot()`, `bin_bo_alloc()`, `vc4_v3d_bin_bo_get/put()`, runtime suspend/resume callbacks, and component bind/unbind; uses `vc4_regs.h` V3D registers and vc4 job/seqno infrastructure.
- Risks/study notes: `bin_bo_alloc()` loops until a 16MB BO fits within one 256MB address window, reflecting a hardware addressing constraint; bin-slot exhaustion waits on the last render job’s seqno, so allocator pressure directly feeds into submit latency and reset/PM correctness.
