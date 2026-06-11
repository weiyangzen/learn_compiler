# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_usb.h`
- Purpose: USB transport protocol header defining packet type tags, bootloader commands/responses, firmware block headers, and the per-device `if_usb_card` state.
- Key symbols: `CMD_TYPE_REQUEST/DATA/INDICATION`, `BOOT_CMD_*`, `bootcmd`, `bootcmdresp`, `if_usb_card`, `fwheader`, `fwdata`, `fwsyncheader`, `FW_HAS_DATA_TO_RECV`, and `FW_HAS_LAST_BLOCK`.
- Dependencies/integration: shared by `if_usb.c`; structures describe bootloader-visible message layouts and driver firmware-download bookkeeping.
- Risks/study notes: boot/firmware structs are binary protocol ABI; `if_usb_card` mixes transport state, firmware-download state, and runtime URB state, so teardown ordering matters.
