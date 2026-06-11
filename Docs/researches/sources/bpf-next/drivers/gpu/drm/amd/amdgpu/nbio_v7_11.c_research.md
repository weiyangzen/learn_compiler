# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`
- Purpose: NBIO v7.11 backend for later hardware with PF1/BX1 register banks, PCIE-port doorbell programming, VPE support, and split index/data accessors for both NBIO and PCIe port space.
- Important symbols: `nbio_v7_11_funcs`, `nbio_v7_11_hdp_flush_reg`; notable helpers are `vpe_doorbell_range()`, `get_pcie_port_index_offset()`, `get_pcie_port_data_offset()`, and generation-specific clock-gating/light-sleep register programming.
- Dependencies/integration: generated `nbio_7_11_0_*` headers, KFD remap constants, PCIE-port access macros, and `amdgpu_ip_version()` checks in init.
- Risks/study notes: header declares `nbio_v7_11_ras_funcs`, but this file does not define RAS logic; VCN/SDMA doorbells ignore `instance` for SDMA and only distinguish 0/1 for media blocks, matching visible hardware assumptions but worth validating against engine topology.
