# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_reg_init.c

Source group: `group-001366-0c97df607f7a`
Grouped report: `Docs/researches/groups/group-001366-0c97df607f7a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/vega20_reg_init.c`
Purpose: Vega20 SoC bootstrap for register base tables and doorbell index assignments.

Important symbols/configuration: `vega20_reg_base_init()` fills `adev->reg_offset[hwip][instance]` for many HW blocks (`GC`, `HDP`, `MMHUB`, `ATHUB`, `NBIO/NBIF`, `MP0/1`, `UVD`, `VCE`, `DF`, `DCE`, `OSSSYS`, `SDMA0/1`, `SMUIO`, `THM`, `CLK`, `UMC`, `RSMU`) using the generated `*_BASE.instance[i]` tables from `vega20_ip_offset.h`. `vega20_doorbell_index_init()` populates the ASIC-specific doorbell map for KIQ, MEC rings, GFX ring0, SDMA engines, IH, UVD/VCE/VCN rings, the non-CP range, `max_assignment`, and `sdma_doorbell_range`.

Dependencies: core amdgpu device definitions plus SOC15 support and the generated Vega20 IP offset header.

Integration role: this is static platform wiring used very early so later code can compute MMIO register addresses and doorbell slots generically. `vega20_ih.c` relies on the IH doorbell base initialized here.

Risks: the file is mostly hardcoded mapping data, so correctness depends entirely on the generated tables and constants matching the ASIC. A bad offset or doorbell constant would misroute MMIO or interrupts globally. `NBIF_HWIP` reuses `NBIO_BASE`, which is intentional-looking but worth verifying when comparing ASIC generations. Study this as a data map rather than an algorithm.
