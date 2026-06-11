# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.c

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.c`
- Purpose: AMDGPU I2C bus support for both hardware AtomBIOS-backed buses and software bit-banged GPIO buses, plus router programming helpers for DDC/CD muxes.
- Important symbols/configuration: bit-bang pre/post transfer GPIO sequencing, `amdgpu_i2c_create`, `amdgpu_i2c_init/fini/lookup`, and router helpers `amdgpu_i2c_router_select_ddc_port` / `_cd_port`.
- Dependencies: Linux I2C core, AtomBIOS/DP helpers, GPIO-style MMIO register access, DRM connector/router metadata, and module parameter `amdgpu_hw_i2c`.
- Integration role: provides display/DDC-side I2C transport used by connector probing, EDID reads, and board-specific mux/router programming.
- Risks: router helper failures are silently ignored; `amdgpu_i2c_fini` only nulls stored pointers and relies on adapter lifetime being managed elsewhere; bit-banged mode directly manipulates pad registers and assumes correct register masks in `amdgpu_i2c_bus_rec`.
- Study notes: `amdgpu_i2c_create` is the main branch point: hardware I2C goes through AtomBIOS callbacks; otherwise the file sets up standard `i2c-algo-bit` hooks.
