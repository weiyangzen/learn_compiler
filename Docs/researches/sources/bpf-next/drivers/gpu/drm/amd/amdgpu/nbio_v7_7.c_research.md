# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`
- Purpose: NBIO v7.7 backend for later Navi-class parts, using PF0/BX1 style register banks and adding init-time `BIF0_PCIE_MST_CTRL_3` programming plus v7.7 clock/light-sleep control.
- Important symbols: `nbio_v7_7_funcs`, `nbio_v7_7_hdp_flush_reg`; includes PCIE-port index/data accessors and a simple `init_registers()` rev-specific strap update.
- Dependencies/integration: generated `nbio_7_7_0_*` headers, KFD constants, PCIE-port accessors, and `amdgpu_ip_version()` for the strap quirk.
- Risks/study notes: header advertises `nbio_v7_7_ras_funcs`, but no RAS implementation is visible here; like v7.2/v7.11, some helpers effectively assume a single SDMA/VCN register despite instance parameters.
