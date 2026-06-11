# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c.c`
- Purpose: thin I2C dispatch layer that detects OEM BIOS-defined devices and routes commands to either hardware I2C or software bit-banging.
- Important symbols/config: `dce_i2c_oem_device_present` queries BIOS `fw_info.oem_i2c_*` and `get_i2c_info`; `dce_i2c_submit_command` prefers `acquire_i2c_hw_engine` then falls back to `dce_i2c_submit_command_sw`.
- Integration role / risks / study notes: this file is mostly policy glue; the main behavior to verify is fallback correctness and that `ddc`/`cmd` null checks stop early before lower layers touch GPIO or MMIO.
