# Research: sources/bpf-next/drivers/iio/pressure/mprls0025pa.h

Source group: `group-001960-6a0c2641aeb3`
Grouped report: `Docs/researches/groups/group-001960-6a0c2641aeb3_research.md`

## `sources/bpf-next/drivers/iio/pressure/mprls0025pa.h`
- Purpose: Shared header for MPR core and bus frontends.
- Key symbols: protocol constants (`MPR_CMD_SYNC`, `MPR_CMD_NOP`, packet lengths), `enum mpr_func_id`, `struct mpr_data`, `struct mpr_ops`, and `mpr_common_probe()`.
- Dependencies/integration: `struct mpr_data` embeds both direct-mode raw buffers and buffered output layout (`pres` + aligned timestamp).
- Risks/study notes: `tx_buf` size equals measurement size, so write paths only use the first command byte plus whatever fixed packet length the frontend sends.
