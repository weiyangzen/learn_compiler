# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c

Source group: `group-001390-8197f6519b8b`
Grouped report: `Docs/researches/groups/group-001390-8197f6519b8b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c`
- Purpose: MMIO-driven DDC/I2C engine implementation with arbitration, buffer packing, transaction programming, status polling, reply extraction, and generation-specific constructor tuning.
- Important symbols/config: `setup_engine`, `process_transaction`, `execute_transaction`, `get_channel_status`, `set_speed`, `acquire_i2c_hw_engine`, `dce_i2c_hw_engine_submit_payload`, `dce_i2c_submit_command_hw`; relies on `resource_pool`, GPIO/DDC open/close, and `DC_I2C_*` register fields.
- Integration role / risks / study notes: this is the fast path for EDID/DDC/HDCP-style traffic. Visible risks include subtle arbitration/reset sequences, the `cntl_stuck_hw_workaround` dependency on a known stuck-state quirk, and a code-reading concern that `buffer_used_bytes += length + 1` occurs after write loops decrement `length`, which appears to undercount buffered write payload bytes.
