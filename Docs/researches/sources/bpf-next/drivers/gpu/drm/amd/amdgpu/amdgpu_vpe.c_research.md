# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.c

Source group: `group-001332-dcbb5932e9dd`
Grouped report: `Docs/researches/groups/group-001332-dcbb5932e9dd_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.c`
- Purpose: brings up and operates the VPE (Video Processing Engine) IP block, including firmware, ring submission, DPM programming, power management, reset, and sysfs exposure.
- Important symbols/config: `amdgpu_vpe_configure_dpm()` derives four FW DPM levels and ratio registers from PM clock tables; `amdgpu_vpe_init_microcode()` loads VPE firmware and registers PSP load metadata; `vpe_ring_funcs` defines the ring ABI (`emit_ib`, `emit_fence`, `emit_pipeline_sync`, `emit_vm_flush`, preemption, begin/end use, reset); `vpe_ip_funcs` exposes lifecycle hooks.
- Dependencies: firmware APIs, PM/DPM, PSP firmware loader, SOC15 flush helpers, ring/IB/fence infrastructure, doorbells/MMIO register access, powergating, and IP-version-specific VPE v6.1 helpers.
- Integration role: registers a dedicated `AMDGPU_RING_TYPE_VPE` ring on `MMHUB0`, supports VM flushes for submitted jobs, lazily powers VPE on first use, and schedules idle power-down through delayed work.
- Risks: ring control mixes doorbell and MMIO modes and duplicates some writes in collaborate mode; preemption/reset/powergating sequencing is timing-sensitive; DPM setup silently falls back to disabling DPM on invalid clock-table input.
- Study notes: read as two halves: 1) block lifecycle (`early_init/sw_init/hw_init/...`), 2) ring packet encoding (`vpe_ring_emit_*`). The ring function table is the best summary of what the hardware queue supports.
