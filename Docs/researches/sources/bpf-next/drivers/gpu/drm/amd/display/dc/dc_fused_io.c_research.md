# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_fused_io.c`
- Purpose: builds DMUB fused I/O command sequences for HDCP-style atomic `write -> poll -> read` operations over I2C or AUX.
- Important symbols/config: `op_i2c_convert`, `op_aux_convert`, `atomic_write_poll_read`, `dm_atomic_write_poll_read_i2c`, `dm_atomic_write_poll_read_aux`; commands are packed into `union dmub_rb_cmd[3]` with `DMUB_CMD__FUSED_IO_EXECUTE`, timeout aggregation, and `ddc_line` derived from `link->ddc->ddc_pin->pin_data->en`.
- Dependencies/integration/risk: depends on `dc_fused_io.h`, `dm_helpers.h`, and `gpio.h`; it integrates HDCP atomic ops with DMUB execution via `dm_helpers_execute_fused_io`. Visible risks: readback copies from `commands[0].fused_io.request.buffer` instead of the third command buffer, and success is judged only from `commands[0]` status, so correctness depends on DMUB command-buffer semantics not shown here.
