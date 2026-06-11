# Research: sources/bpf-next/drivers/media/usb/airspy/Kconfig

Source group: `group-002242-3a369d061dd8`
Grouped report: `Docs/researches/groups/group-002242-3a369d061dd8_research.md`

## `sources/bpf-next/drivers/media/usb/airspy/Kconfig`
- Purpose: Kconfig entry for the AirSpy USB SDR driver.
- Important symbols/configuration: `config USB_AIRSPY`; `tristate`; depends on `VIDEO_DEV`; selects `VIDEOBUF2_VMALLOC`; module name comment says built module is `airspy`.
- Dependencies: V4L2 core and videobuf2 vmalloc backend.
- Integration role: exposes the build option under the USB SDR section sourced from `drivers/media/usb/Kconfig`.
- Risks: only minimal dependencies are declared here; runtime USB or SDR-specific requirements are not expressed in this snippet.
- Study notes: straightforward single-driver Kconfig stanza.
