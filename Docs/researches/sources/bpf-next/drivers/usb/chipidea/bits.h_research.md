# Research: sources/bpf-next/drivers/usb/chipidea/bits.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/bits.h`
- Purpose: centralized register-bit definitions for ChipIdea hardware blocks.
- Important symbols: ID/version masks, `USBCMD_*`, `USBi_*`, `PORTSC_*`, `DEVLC_*`, `OTGSC_*`, `USBMODE_*`, `ENDPTCTRL_*`, PHY interface encodings (`PTS_*`).
- Dependencies/integration: used by almost every ChipIdea source file for register access, test mode, OTG, host suspend, and gadget endpoint control.
- Risks/study notes: `PORTSC_PHCD(d)` and separate `DEVLC_*`/`PORTSC_*` encodings are easy to misuse because LPM-capable and non-LPM variants differ. This file is effectively the ABI contract to the hardware register map.
