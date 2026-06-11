# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.h

Source group: `group-001325-2d6f4f753708`
Grouped report: `Docs/researches/groups/group-001325-2d6f4f753708_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_i2c.h`
- Purpose: public I2C helper declarations.
- Important symbols/configuration: creation, init/fini, lookup, and router-selection prototypes.
- Dependencies: depends on types declared elsewhere (`amdgpu_i2c_chan`, `amdgpu_device`, `amdgpu_connector`).
- Integration role: exposes the display-side I2C utility surface to other AMDGPU files.
- Risks: `amdgpu_i2c_destroy` is declared but not present in the provided implementation subset, so its actual ownership/cleanup behavior is outside this prompt.
- Study notes: useful mainly as a map of externally consumed entry points.
