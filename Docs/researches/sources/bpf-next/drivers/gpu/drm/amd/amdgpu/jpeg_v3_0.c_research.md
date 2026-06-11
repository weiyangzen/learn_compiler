# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c`
- Purpose: JPEG v3.0 IP block support, structurally similar to v2.0 but with updated harvesting checks and static power-gating behavior.
- Important symbols: `jpeg_v3_0_ip_funcs`, `jpeg_v3_0_dec_ring_vm_funcs`, `jpeg_v3_0_start/stop`, `jpeg_v3_0_disable_static_power_gating`, and `jpeg_v3_0_ring_reset`.
- Configuration: one instance/one ring; harvesting is skipped for UVD IP versions `3.1.1/3.1.2` but enforced otherwise; uses doorbells and shared v2.0 packet emit helpers.
- Dependencies/integration: generic JPEG sw/init paths, SOC15 register access, DPM enable/disable, sysfs reset mask, and VCN 2.0 JPEG IRQ IDs.
- Risks: `set_powergating_state` formatting suggests minimal review; static power-gating toggles both anti-hang and PG mode bits, so sequencing mistakes would be costly; reset still restarts the whole block.
- Study notes: this is mostly a maintenance-generation port; compare it against v2.0 to see what changed in gating semantics vs what stayed reusable.
