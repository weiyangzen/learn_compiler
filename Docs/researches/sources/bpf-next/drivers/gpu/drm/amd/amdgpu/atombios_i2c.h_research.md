# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.h

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.h`
- Purpose: declarations for the ATOMBIOS I2C adapter functions.
- Important symbols/configuration: exports `amdgpu_atombios_i2c_xfer`, `amdgpu_atombios_i2c_func`, and `amdgpu_atombios_i2c_channel_trans`.
- Dependencies: tied to Linux `i2c_adapter`/`i2c_msg` and `struct amdgpu_device`.
- Integration role: used when wiring AMDGPU I2C buses into the kernel I2C framework.
- Risks: none in the header itself beyond the narrow helper API surface.
- Study notes: minimal header; the `.c` file contains all substantive behavior.
