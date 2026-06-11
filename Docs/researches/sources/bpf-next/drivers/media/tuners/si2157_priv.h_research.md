# Research: sources/bpf-next/drivers/media/tuners/si2157_priv.h

Source group: `group-002241-0395c63f27cb`
Grouped report: `Docs/researches/groups/group-002241-0395c63f27cb_research.md`

## `sources/bpf-next/drivers/media/tuners/si2157_priv.h`
Purpose: private state and constants for the Si2157 driver family. Important symbols: `struct si2157_dev` holds frontend linkage, active/inversion/firmware flags, current tuned state, delayed RSSI work, and optional media-entity pads; `enum si2157_part_id`, `struct si2157_tuner_info`, and firmware filename macros define revision-to-firmware mapping; `struct si2157_cmd` models command buffers; `SUPPORTS_1700KHz` and `SUPPORTS_ATV_IF` gate feature branches. Dependencies/integration: shared by `si2157.c`, Linux firmware framework, V4L2 media-controller types, and DVB frontend code. Risks: firmware naming includes an apparent mismatch (`SI2158_50_FIRMWARE` maps to `"dvb_driver_si2178_rom50.fw"`), which may be intentional naming history but is worth verifying. Study notes: this file is the best index for feature matrix and per-part capability differences.
