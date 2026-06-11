# Research: sources/bpf-next/drivers/iio/light/cros_ec_light_prox.c

Source group: `group-001953-9f37a77d94d5`
Grouped report: `Docs/researches/groups/group-001953-9f37a77d94d5_research.md`

## `sources/bpf-next/drivers/iio/light/cros_ec_light_prox.c`
- Purpose: ChromeOS EC-backed IIO wrapper for either one light sensor or one proximity sensor, presenting EC motion-sense data through standard IIO interfaces.
- Important symbols/config: `cros_ec_light_prox_state` embeds `cros_ec_sensors_core_state`; read/write paths special-case raw/prox, processed/light, `CALIBBIAS`, and `CALIBSCALE` while delegating common attributes to core helpers.
- Dependencies/integration: tightly coupled to `cros_ec_sensors_core`, EC host commands (`MOTIONSENSE_CMD_SENSOR_OFFSET`, `..._RANGE`), triggered-buffer capture helpers, and platform IDs `cros-ec-prox` / `cros-ec-light`.
- Risks/study notes: only a single data channel plus timestamp is exposed because the EC already merges sensor data; calibration scale is packed/unpacked as EC 16.16-ish range format; most behavior lives in the shared EC core, so this file is mainly an adaptation layer.
