# Research: sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.h

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nvidia/tegra-vde/vde.h`
- **Purpose:** Shared ABI/internal definitions for the Tegra VDE driver: register/alignment constants, core device/context/buffer structures, and cross-file function declarations.
- **Important symbols/config:** Alignment constants `BSEV_ALIGN`, `FRAMEID_ALIGN`, `SXE_BUFFER`, `VDE_ATOM` encode hardware layout constraints; `struct tegra_coded_fmt_desc` abstracts codec-specific run/wait callbacks and decoded format lists; `struct tegra_vde`, `struct tegra_ctx`, and `struct tegra_m2m_buffer` are the key runtime objects.
- **Dependencies:** Pulls in V4L2 mem2mem, vb2 dma-contig/dma-sg, media device, IOVA, workqueue, completion, and DMA direction headers. Function declarations show the module split across V4L2, H.264 decode, IOMMU, and dmabuf-cache helpers.
- **Integration role:** Defines the contract between the platform core and V4L2 front-end. `frames[]` in `struct tegra_vde` suggests persistent DPB-style frame tracking for H.264, while `struct tegra_ctx_h264` caches pointers to request control payloads.
- **Risks:** Several fields are pointer-backed views into V4L2 control storage (`decode_params`, `sps`, `pps`), so lifetime depends on correct request/setup ordering. `struct tegra_ctx` uses a flexible array `ctrls[]`; callers must allocate it with the exact control count.
- **Study notes:** `vb_to_tegra_buf()` and `tegra_vde_reg_base_name()` are small but useful helpers when following buffer ownership and tracing MMIO access.
