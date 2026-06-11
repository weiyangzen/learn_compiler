# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- Purpose: Vega-era NBIO v6.1 implementation for memory access enablement, SDMA/IH doorbells, clock gating, ASPM/LTR, PCIe init, and MMIO remap.
- Important symbols: `nbio_v6_1_funcs`, `nbio_v6_1_hdp_flush_reg`; uses `smn*` constants plus sideband register field defines copied locally for ASPM/LTR.
- Dependencies/integration: generated `nbio_6_1_*` headers, KFD ioctl constants, `vega10_enum.h`, and PCIe sideband accessors; exposed via the function table only.
- Risks/study notes: no VCN doorbell helper in this generation; several register masks/shifts are locally redefined instead of coming from generated headers, which is easy to desynchronize.
