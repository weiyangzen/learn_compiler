# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`
- Purpose: major expansion for JPEG v4.0.3 with multiple JRBC decode rings per instance, per-ring doorbells, SR-IOV MMSCH setup, RRMT-aware register normalization, richer RAS, and per-core reset.
- Important symbols: `jpeg_v4_0_3_dec_ring_*`, `jpeg_v4_0_3_start_jrbc`, `jpeg_v4_0_3_core_stall_reset`, `jpeg_v4_0_3_process_interrupt`, `jpeg_v4_0_3_ras_hw_ops`, `jpeg_v4_0_3_ras_late_init`, and `jpeg_v4_0_3_ip_block`.
- Configuration: `adev->jpeg.num_jpeg_rings = AMDGPU_MAX_JPEG_RINGS_4_0_3`; source-ID table covers JPEG0..JPEG7 decode traps; `ring->me` selects JPEG instance and `ring->pipe` selects JRBC core; external register accesses may normalize offsets unless `RRMT_ENABLED`.
- Dependencies/integration: uses MMSCH v4.0.3 VF init tables, per-AID instance mapping, writeback-backed doorbell wptr reads, ACA/RAS integration, poison IRQs, and shared JPEG helper layers.
- Risks: `jpeg_v4_0_3_is_idle` initializes `ret` to `false`, so the visible logic will always report non-idle; `wait_for_idle` accumulates with `ret &= ...` from zero, also suspicious; `set_irq_funcs` updates `adev->jpeg.inst->irq.num_types` repeatedly on the first instance only; these visible patterns look bug-prone.
- Study notes: this is the most complex file in the set. Focus on three axes: multi-ring addressing (`pipe` offset math), VF init table generation, and RAS/ACA plumbing.
