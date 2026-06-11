# Research: sources/bpf-next/sound/usb/line6/podhd.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/line6/podhd.c`
- **Purpose:** Driver for POD HD and POD X3 family devices, covering PCM, optional control interface claiming, startup probing, sysfs metadata, and monitor-volume control.
- **Important symbols/configuration:** `podhd_pcm_properties` is 48 kHz stereo `S24_3LE`; `podx3_pcm_properties` exposes 8-channel capture. `podhd_dev_start()` sends vendor control requests plus several `line6_read_data()` calls and extracts a 24-bit firmware version. `podhd_set_monitor_level()` maps integer `0..100` to raw little-endian float payloads via `float_zero_to_one_lookup[]`.
- **Dependencies:** Line 6 core (`line6_probe`, `line6_init_pcm`, `line6_read_serial_number`, `line6_send_raw_message`), ALSA control/PCM, and USB control transfers/interface claiming.
- **Integration role:** `podhd_init()` conditionally claims a separate control interface, installs sysfs attrs under `podhd/`, sets up PCM, optionally installs `"Monitor Playback Volume"`, and either registers immediately or defers registration through `startup_work`.
- **Risks:** `podhd_init()` claims `ctrl_if` for devices with `LINE6_CAP_CONTROL`, but `podhd_disconnect()` only releases it for `LINE6_CAP_CONTROL_INFO`; that mismatch is a strong cleanup risk for devices that have control but no control-info capability. `podhd_startup()` ignores `podhd_dev_start()` failures and still proceeds to read serial/register the card. The protocol constants in startup and monitor messages are mostly undocumented magic values.
- **Study notes:** This file is a good contrast with `pod.c`: POD HD monitor control uses raw binary control payloads, not sysex nibble encoding, and some models expose richer PCM topology (`PODX3` capture channels).
