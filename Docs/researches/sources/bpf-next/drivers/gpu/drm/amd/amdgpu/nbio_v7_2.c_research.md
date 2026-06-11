# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`
- Purpose: NBIO v7.2 family backend with multiple sub-generation branches (`7.2.1/7.3.0/7.5.0/7.5.1`) for rev-ID, FB enable, light-sleep, and init-register differences.
- Important symbols: `nbio_v7_2_funcs`, `nbio_v7_2_hdp_flush_reg`; prominent helpers are `get_pcie_port_*_offset()`, per-IP light-sleep programming, and init logic that switches between `regPCIE_CONFIG_CNTL` and `regBIF1_PCIE_MST_CTRL_3`.
- Dependencies/integration: generated `nbio_7_2_0_*` headers, KFD constants, PCIE-port access macros, and explicit local register aliases for Yellow Carp–style variants.
- Risks/study notes: this file is heavily branchy on exact IP version, so adjacent ASIC enablement is fragile; only one VCN/SDMA register is programmed regardless of `instance`, implying external topology assumptions.
