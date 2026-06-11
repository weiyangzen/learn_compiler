# Research: sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.c

Source group: `group-004223-ba60dc729e71`
Grouped report: `Docs/researches/groups/group-004223-ba60dc729e71_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/tas2781_hda.c`
Purpose: shared TAS2781-family HDA support code: calibration extraction from EFI, generic HDA remove helper, and reusable ALSA kcontrol callbacks for profile/program/config selection.

Important symbols/configuration:
- `tasdev_fct_efi_guid[]` exposes vendor-specific EFI GUIDs for DELL/HP/LENOVO-style calibration storage.
- Calibration handling:
  - `cali_cnv()` reorders register fields and converts them to big-endian words.
  - `tas2781_apply_calib()` parses two on-disk/UEFI calibration formats:
    - V2/V3 format keyed by `tmp_val[0] == 2781`, with CRC32 verification and optional calibration-register-address node.
    - legacy V1 fixed-layout format with a different CRC window.
  - It rewrites calibration blobs into the device’s expected per-device format and optionally updates register addresses for `TASDEV_BASIC`.
  - `tas2781_save_calibration()` fetches EFI variables from one of two variable names and then calls `tas2781_apply_calib()`.
- `tas2781_hda_remove()` centralizes common HDA teardown: `component_del()`, PM disable, and `tasdevice_remove()`.
- Exported generic control callbacks:
  - profile info/get/set,
  - program info/get/put,
  - config info/get/put.
  These mostly clamp values, guard with `codec_lock`, and mutate fields in `tasdevice_priv`.

Dependencies/integration:
- Depends on EFI runtime services, CRC32, TAS device common structs (`tasdevice_priv`, `calidata`, `cali_reg`), HDA component ops, and ALSA control APIs.
- Shared by both I2C and SPI TAS2781 HDA bindings.

Risks/study notes:
- Calibration parsing mutates raw buffer contents in place and assumes specific EFI layouts; endian/offset handling is critical.
- On CRC failure the code zeroes `total_sz` and continues with default firmware behavior; that is a deliberate degraded mode.
- `catlog_id` selects vendor GUID; bindings must set it correctly before calling calibration load.
