# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/xfer_mode_rate.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/xfer_mode_rate.h`
- Purpose: constants for HCI v2 transfer-mode and transfer-rate tables/encodings.
- Important symbols: fixed mode indices (`XFERMODE_IDX_I3C_SDR`, `XFERMODE_IDX_I2C`), fixed rate IDs (`XFERRATE_I3C_SDR0`..`USER7`, `XFERRATE_I2C_FM`..`USER7`), and table bit definitions (`XFERRATE_MODE_ID`, `XFERRATE_ACTUAL_RATE_KHZ`).
- Integration role: `cmd_v2.c` uses the mode/rate IDs to populate unified descriptors; `ext_caps.c` uses the masks to decode capability tables.
- Study notes: comments make the contract explicit: only some indices/rates are mandatory, while others must be discovered from extended capabilities, though current command code still hard-codes common choices.
