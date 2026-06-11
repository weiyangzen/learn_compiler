# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.c`
- Purpose: JPEG IP block implementation for v2.0, with full amdgpu IP lifecycle hooks, ring setup, doorbell support, power/clock gating, idle detection, reset handling, and register-dump support.
- Important symbols: `jpeg_v2_0_ip_funcs`, `jpeg_v2_0_dec_ring_vm_funcs`, `jpeg_v2_0_start/stop`, `jpeg_v2_0_set_powergating_state`, `jpeg_v2_0_ring_reset`, and the `jpeg_reg_list_2_0[]` dump list.
- Configuration: uses one JPEG instance/one ring, assigns doorbell index from `adev->doorbell_index.vcn.vcn_ring0_1`, sets `jpeg_pitch` internal/external register mappings, and advertises reset capabilities via sysfs mask initialization.
- Dependencies/integration: depends on generic JPEG helpers (`amdgpu_jpeg_sw_init/resume/suspend`, reg dump, sysfs reset mask), SOC15 register access, VCN 2.0 IRQ source IDs, amdgpu DPM, and MMHUB VM flush helpers. Exported as `jpeg_v2_0_ip_block`.
- Risks: power-gating transitions are stateful and only partly guarded by status checks; clock-gating enable/disable directly twiddles several gate bits and assumes idleness; ring reset restarts the entire JPEG block, not just ring state.
- Study notes: this file becomes the template for later generations: common IP block lifecycle around a single decode ring plus reusable ring function patterns.
