# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.c

Source group: `group-001334-3942479ac4b8`
Grouped report: `Docs/researches/groups/group-001334-3942479ac4b8_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/atombios_i2c.c`
- Purpose: ATOMBIOS-driven hardware I2C transport for display-side devices such as DDC/EDID paths and simple sideband transactions.
- Important symbols/configuration: `TARGET_HW_I2C_CLOCK` is fixed at 50; `ATOM_MAX_HW_I2C_WRITE` and `ATOM_MAX_HW_I2C_READ` reflect BIOS command limits, not hardware limits; `amdgpu_atombios_i2c_process_i2c_ch` packages `PROCESS_I2C_CHANNEL_TRANSACTION_PS_ALLOCATION` and serializes access with `chan->mutex`; `amdgpu_atombios_i2c_xfer` adapts Linux `i2c_msg` arrays into chunked BIOS transactions.
- Dependencies: uses the ATOM `ProcessI2cChannelTransaction` command table, `adev->mode_info.atom_context->scratch` for returned data, Linux I2C core types, and `amdgpu_atombios_copy_swap` for readback byte handling.
- Integration role: provides the adapter callbacks for AMDGPU’s I2C channels and a direct one-shot helper `amdgpu_atombios_i2c_channel_trans`.
- Risks: write transactions larger than 3 bytes are rejected and chunking logic may not match devices that expect register index plus multi-byte payload atomically; `amdgpu_atombios_i2c_channel_trans` does not clear or inspect status like the main path; fixed 50 kHz may matter for marginal devices.
- Study notes: the BIOS command ABI is unusually constrained. Read `amdgpu_atombios_i2c_xfer` together with Linux I2C semantics to understand why probe, read, and write cases diverge.
