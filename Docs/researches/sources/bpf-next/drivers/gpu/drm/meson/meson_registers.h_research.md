# Research: sources/bpf-next/drivers/gpu/drm/meson/meson_registers.h

Source group: `group-001707-b728f76b96be`
Grouped report: `Docs/researches/groups/group-001707-b728f76b96be_research.md`

## `sources/bpf-next/drivers/gpu/drm/meson/meson_registers.h`
- Purpose: Central hardware register and bitfield catalog for Meson DRM/VPU blocks, plus helper `_REG()` and `writel_bits_relaxed()`.
- Key symbols/config: Large register namespace covering VPP, VIU, VENC, RDMA, HDMI, AFBC, OSD blend/scalers, LCD timing, and more. The `_REG(reg)` macro encodes the “register index << 2” addressing convention used throughout the driver.
- Dependencies/integration: Nearly every source file in this subset depends on it for symbolic register access. It is effectively the ABI between driver code and the hardware MMIO map.
- Risks/study notes: This file mixes multiple SoC generations and blocks in one namespace, so using the wrong symbol on the wrong compatible is easy. Several fields/macros embed policy assumptions; tracing actual register consumers is necessary before refactoring.
