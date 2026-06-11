# Research: sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_i2c.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda_i2c.c`
Purpose: I2C HDA binding for multiple TI speaker-amp variants (`TAS2781`, `TAS2770`, `TAS2563`, `TAS5825`) plus their HDA control/firmware integration.

Important symbols/configuration:
- Probe-time chip detection in `tas2781_hda_i2c_probe()` is based on `dev_name()` patterns, not only ACPI IDs. It assigns:
  - `device_name` HID,
  - `hda_chip_id`,
  - optional `chip_id`,
  - calibration saver function,
  - optional global I2C address.
- `tas2781_read_acpi()`:
  - finds the ACPI node by HID,
  - enumerates I2C serial-bus resources through `tas2781_get_i2c_res()` to discover per-device addresses,
  - reads subsystem ID,
  - for ASUS subsystem IDs, temporarily injects a `speakerid-gpios` mapping and reads a speaker-ID GPIO.
- Playback hook:
  - on `HDA_GEN_PCM_ACT_OPEN`, runtime-resumes, switches tuning on, marks `playback_started`.
  - on close, switches tuning off and autosuspends.
- Kcontrol callbacks:
  - `tas2781_amp_getvol/putvol()` delegate to shared TAS helpers under `codec_lock`.
  - `tas2781_force_fwload_get/put()` exposes a boolean firmware-force flag.
- Control tables vary by chip family: `tas2770_snd_controls`, `tas2781_snd_controls`, `tas5825_snd_controls`, plus generic profile/program/config controls.
- `tas2563_save_calibration()` is a separate EFI-variable reader for per-register EFI names (`R0_%d`, etc.), producing per-device big-endian calibration blobs.
- Firmware loading:
  - `tasdev_fw_ready()` parses RCA firmware, adds base controls, and for DSP-capable chips calls `tasdevice_dspfw_init()`.
  - `tasdevice_dspfw_init()` loads DSP firmware, adds program/config controls, initializes defaults, and applies calibration if available.
- Component binding:
  - `tas2781_hda_bind()` selects `catlog_id` from codec subsystem vendor, installs the component slot, and kicks `tascodec_init(..., tasdev_fw_ready)`.
  - `tas2781_hda_unbind()` removes controls and firmware state.
- PM:
  - runtime suspend stops tuning if playback is active,
  - runtime resume reloads current program,
  - system resume resets cached device state, reapplies program/config/init profile, and resumes tuning if needed.

Dependencies/integration:
- Depends on TI TAS firmware/common libraries (`tasdevice_*`, `tascodec_init`, parsers, reset, tuning), HDA component framework, EFI, ACPI, runtime PM, and several TLV headers.
- Bridges TI multi-amp devices into the generic HDA side-codec component framework.

Risks/study notes:
- Device detection is highly name-pattern driven and mixes `strstr()`/`strstarts()` checks; support depends on exact bus naming conventions.
- Control cleanup assumes only a small fixed control set; partial-control-add failures need careful reading.
- Firmware/calibration flow is asynchronous from component bind and varies significantly by chip family.
- `speaker_id` handling is only implemented for certain ASUS designs and older `INT8866` code paths explicitly tolerate missing subsystem IDs.
