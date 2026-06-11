# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.c

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.c`
- Purpose: Small helper for the VPU register-DMA engine, letting the driver queue register writes and replay them on VSYNC.
- Key symbols/config: `meson_rdma_init/free/setup/stop/reset`, private `meson_rdma_writel()`, synchronized write helper `meson_rdma_writel_sync()`, and `meson_rdma_flush()`. A fixed 4 KiB coherent buffer is used as descriptor storage.
- Dependencies/integration: Used by G12A AFBC code to atomically stage MAFBC register writes. Relies on RDMA register definitions from `meson_registers.h` and `priv->rdma` storage inside `meson_drm`.
- Risks/study notes: Only channel 1 is used; there is no IRQ handling and overflow just warns once. `flush()` assumes at least one queued entry; callers should avoid empty flushes. Descriptor format is hardcoded as register/value pairs.
