# Research: sources/bpf-next/drivers/media/i2c/saa6752hs.c

Source group: `group-002150-7960fb47cc5b`
Grouped report: `Docs/researches/groups/group-002150-7960fb47cc5b_research.md`

## `sources/bpf-next/drivers/media/i2c/saa6752hs.c`
Purpose: Driver for the SAA6752HS MPEG-2 encoder. It configures MPEG transport stream parameters, bitrate/audio mode, aspect ratio, and accepted output frame sizes.

Important symbols/configuration: `struct saa6752hs_state` stores revision, AC-3 capability, MPEG parameters, selected video format, and a V4L2 ctrl handler. `param_defaults` seeds PIDs, aspect, audio encoding, and bitrate defaults. `PAT`, `PMT`, and `PMT_AC3` are MPEG SI templates pushed to the encoder, with CRC recomputed in `saa6752hs_init()`. `saa6752hs_set_bitrate()` programs bitrate/audio registers and derives total mux bitrate. `saa6752hs_s_ctrl()` maps V4L2 MPEG controls into `params`, while `saa6752hs_try_ctrl()` enforces `peak >= nominal` in VBR mode.

Dependencies/integration: Uses V4L2 subdev core/video/pad ops and V4L2 control menus for MPEG controls. Uses `crc32_be()` to finalize PAT/PMT tables. The `.init` subdev op performs the real encoder programming and stream-table upload.

Risks/study notes: Most I2C writes ignore return values, so programming failures are largely silent. `saa6752hs_chip_command()` busy-waits up to 3 seconds for completion but does not validate the initial command write/read. Format handling is PAL-shaped in comments and tables; NTSC support is implied only by `s_std`. Good file to study old-style hardware MPEG encoder setup via V4L2 controls rather than raw ioctl-specific code.
