# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`
- Purpose: JPEG v4.0.5/4.0.6 support with optional DPG mode, multi-instance handling, and poison interrupt handling folded into the main IRQ path.
- Important symbols: `jpeg_v4_0_5_start/stop`, `jpeg_v4_0_5_start_dpg_mode`, `jpeg_engine_4_0_5_dpg_clock_gating_mode`, `jpeg_v4_0_5_process_interrupt`, `jpeg_v4_0_5_ring_reset`, and `jpeg_v4_0_5_ip_block`.
- Configuration: instance count comes from UVD IP version (`4.0.5` => 1, `4.0.6` => 2); one ring per instance; DPG mode uses indirect SRAM optionally and skips ring test; doorbell index advances by `8 * i`.
- Dependencies/integration: shared JPEG sw lifecycle, SOC15 DPG-mode register write helpers, DPM, sysfs reset mask, and VCN 4.0 IRQ source IDs. Poison events are dispatched via `amdgpu_jpeg_process_poison_irq`.
- Risks: `hw_init` explicitly skips ring testing under DPG, reducing validation coverage; poison IRQs are added into `inst[i].irq` rather than a separate RAS IRQ object; `wait_for_idle` returns after the first active instance only.
- Study notes: compared with v4.0, this version’s main novelty is the DPG path and per-instance scaling for 4.0.6 hardware.
