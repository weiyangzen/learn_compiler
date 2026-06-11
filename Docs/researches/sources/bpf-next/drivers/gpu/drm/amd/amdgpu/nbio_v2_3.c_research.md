# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c

Source group: `group-001354-e87ad5337840`
Grouped report: `Docs/researches/groups/group-001354-e87ad5337840_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- Purpose: older Navi-era NBIO v2.3 backend implementing register remap, doorbells, interrupt setup, clock/power-saving toggles, ASPM/LTR programming, and a few PCIe workarounds.
- Important symbols: `nbio_v2_3_funcs`, `nbio_v2_3_hdp_flush_reg`; notable helpers include `enable_aspm()`, `program_aspm()`, `apply_lc_spc_mode_wa()`, `apply_l1_link_width_reconfig_wa()`, and `clear_doorbell_interrupt()`.
- Dependencies/integration: uses `smn*` sideband register constants, `linux/device.h`/`pci.h`, KFD remap constants, PCIe config helpers, and `adev->cg_flags` feature gating; higher layers call these via `adev->nbio.funcs`.
- Risks/study notes: several flows are ASIC- or SR-IOV-specific; the code mixes SOC15 MMIO and PCIE sideband accesses; workarounds are silently conditional on chip IDs and link width, so porting to nearby IPs needs careful auditing.
