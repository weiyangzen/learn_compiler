# Research: sources/bpf-next/sound/usb/line6/toneport.c

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/line6/toneport.c`
- **Purpose:** TonePort/GuitarPort/POD Studio driver with PCM setup, software monitor control, optional capture-source selection, and optional LED support.
- **Important symbols/configuration:** `toneport_pcm_properties` fixes stereo `S16_LE` at 44.1 kHz. `toneport_source_info[]` defines four source-select command codes. `toneport_setup()` syncs a device clock word at address `0x80c6`, sends enable/source commands, initializes LEDs, and schedules delayed PCM-monitor acquisition.
- **Dependencies:** Line 6 PCM/core helpers (`line6_init_pcm`, `line6_pcm_acquire`, `line6_pcm_release`, `line6_read_data`, `line6_read_serial_number`), ALSA controls, USB vendor control messages, and the LED class subsystem.
- **Integration role:** `toneport_init()` installs PCM, monitor and optional `"PCM Capture Source"` controls, reads serial/firmware, registers LEDs for supported devices, performs device setup, and then registers the ALSA card.
- **Risks:** Several command paths ignore transport errors after `toneport_send_cmd()` is called, including source changes and LED updates. `toneport_startup()` unconditionally attempts to acquire the monitor stream and drops the return value. LED registration/removal is careful but device support is hardcoded by `toneport_has_led()`.
- **Study notes:** Unlike POD/POD HD, monitor volume here is a software-monitoring control backed by `line6pcm->volume_monitor` and stream acquire/release, not a device-side gain parameter.
