# Research: sources/bpf-next/include/linux/usb/quirks.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/quirks.h`
- Purpose: bit definitions for whole-device USB quirks used by usbcore.
- Important symbols: `USB_QUIRK_*` bits covering descriptor handling, reset/resume behavior, interval interpretation, LPM/BOS limits, wakeup issues, endpoint ignore, and similar exceptions.
- Dependencies/integration: quirk tables elsewhere set these bits on `usb_device` instances; core and drivers test them to alter generic behavior.
- Risks/study notes: the header is stable but behavior is distributed; several quirks encode protocol-spec deviations that materially affect enumeration and PM.
