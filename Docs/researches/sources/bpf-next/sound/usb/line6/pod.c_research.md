# Research: sources/bpf-next/sound/usb/line6/pod.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/line6/pod.c`
- **Purpose:** Device-specific Line 6 POD/PODxt USB driver for control, PCM, sysfs reporting, and startup sequencing.
- **Important symbols/configuration:** `struct usb_line6_pod` extends `usb_line6` with monitor level, startup state, serial, firmware version, and device ID. `pod_pcm_properties` fixes the audio format at stereo `S24_3LE` with a rational rate of `78125/2` Hz. `pod_startup()` performs delayed version request, serial-number fetch, and eventual `snd_card_register()`.
- **Dependencies:** Line 6 core helpers (`line6_probe`, `line6_init_pcm`, sysex send/read helpers), ALSA controls/PCM, and USB device matching via `pod_id_table` / `pod_properties_table`.
- **Integration role:** `pod_probe()` passes the selected `line6_properties` entry and `pod_init()` into the shared Line 6 probe path. The driver adds sysfs attributes under `pod/` and an ALSA mixer control named `"Monitor Playback Volume"`.
- **Risks:** Message parsing relies on fixed byte offsets in `buffer_message` without local length checks. `pod_set_system_param_int()` ignores transmit failures after allocation succeeds. Startup/card registration is intentionally delayed to avoid a device-side “Invalid Code Error 07”, so control-message timing is part of device correctness.
- **Study notes:** The sysex parameter format is nibble-packed: a 16-bit integer is split across four 4-bit data bytes. The monitor control path is device-side/hardware-monitor oriented, unlike TonePort’s software-monitor control.
