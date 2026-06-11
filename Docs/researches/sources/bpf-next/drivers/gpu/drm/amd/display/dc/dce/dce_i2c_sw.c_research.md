# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_sw.c`
- Purpose: software I2C fallback implemented by bit-banging DDC GPIO lines for start/stop, byte write/read, ACK/NACK handling, and multi-payload commands.
- Important symbols/config: `start_sync_sw`, `stop_sync_sw`, `write_byte_sw`, `read_byte_sw`, `i2c_write_sw`, `i2c_read_sw`, `dce_i2c_sw_engine_set_speed`, `dce_i2c_submit_command_sw`; depends on `dal_ddc_open/close`, `dal_gpio_get_value`, and `dal_gpio_set_value`.
- Integration role / risks / study notes: used when no HW engine is available or supported; visible risks are entirely timing/polling based (`udelay` loops, clock stretching timeout math, minimal retries), so this path is sensitive to platform latency and GPIO behavior.
