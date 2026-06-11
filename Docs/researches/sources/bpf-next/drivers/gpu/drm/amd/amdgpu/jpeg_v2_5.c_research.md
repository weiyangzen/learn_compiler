# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c`
- Purpose: extends JPEG support for v2.5/v2.6, including multi-instance hardware, harvesting detection, per-instance rings/interrupts, and v2.6 RAS poison handling.
- Important symbols: `jpeg_v2_5_early_init`, `jpeg_v2_5_sw_init`, `jpeg_v2_5_start/stop`, `jpeg_v2_5_ring_reset`, `jpeg_v2_5_dec_ring_vm_funcs`, `jpeg_v2_6_dec_ring_vm_funcs`, `jpeg_v2_6_ras_hw_ops`, and both exported IP blocks.
- Configuration: `JPEG25_MAX_HW_INSTANCES_ARCTURUS=2`; instance availability comes from `mmCC_UVD_HARVESTING`; doorbell index increments by `8 * i`; MMHUB choice depends on UVD IP version; ALDEBARAN selects the v2.6 ring start/end packets.
- Dependencies/integration: layers on top of shared JPEG init/suspend/resume paths and reuses v2.0 packet emission helpers. Adds per-instance IRQ routing by client ID (`SOC15_IH_CLIENTID_VCN`/`VCN1`) and optional JPEG RAS plumbing.
- Risks: global `adev->jpeg.cur_state` gates all instances together; `hw_fini` calls power-gating state change inside a per-instance loop, so state tracking is coarse; RAS poison support exists only for selected IP version paths.
- Study notes: key evolution points are instance harvesting, `ring->me` as instance selector, and partial specialization of only the deep-sleep start/end packets for v2.6.
