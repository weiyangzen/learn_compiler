# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- Purpose: constructs the DCE12.0/SOC15-era resource pool for Vega-class hardware, adding SOC base-address arithmetic, pipe harvesting support, newer IRQ service wiring, and optional OEM DDC service creation.
- Important symbols/config: `BASE`/`NBIO_BASE`/`MMHUB_BASE` macros convert per-block offsets into SOC15 MMIO addresses; `dce120_resource_construct()` is the main initializer; `res_cap`, `debug_defaults`, and `config_defaults` define visible capabilities; `dce121_res_create_funcs` selects alternate HW-sequencer register tables for VG20.
- Dependencies: reuses `dce112_validate_bandwidth()` and `dce112_add_stream_to_ctx()` rather than defining its own validation/add-stream path; uses `dal_irq_service_dce120_create`, `dce120_timing_generator_construct`, `dce120_mem_input_construct`, `dce112_i2c_hw_construct`, and link-service DDC creation.
- Integration role: handles SOC15 register topology, chooses valid pipes via `read_pipe_fuses()` on Vega20, builds combo PHY PLLs plus DP DTO, and optionally exposes an OEM I2C-backed DDC device through `pool->base.oem_device`.
- Risks: `dce120_resource_destruct()` destroys `pool->base.irqs` inside the per-pipe loop without nulling it, which is an obvious repeated-destroy hazard; in the harvested-pipe loop, error checks use `pool->base.ipps[i]`/`transforms[i]` after writing to `[j]`, so fuse-skipped cases can check the wrong slot; OPP creation failure logs an error but does not abort immediately.
- Study notes: this file is worth reading alongside DCE11.2 to see the SOC15 MMIO addressing shift and how harvested pipes are compacted from hardware instance index `i` into logical pipe index `j`.
