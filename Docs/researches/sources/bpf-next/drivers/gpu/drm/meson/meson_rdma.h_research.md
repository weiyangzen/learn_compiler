# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.h`
- Purpose: Public API for the minimal RDMA helper layer.
- Key symbols/config: init/free/setup/reset/stop plus `meson_rdma_writel_sync()` and `meson_rdma_flush()`.
- Dependencies/integration: Included by AFBC and potentially other VPU sub-blocks needing synchronized register replay.
- Risks/study notes: No abstraction beyond register write replay; users need to understand channel-1/VSYNC semantics from the `.c`.
