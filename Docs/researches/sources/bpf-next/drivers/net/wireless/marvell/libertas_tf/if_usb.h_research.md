# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.h

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas_tf/if_usb.h`
- Purpose: thinfirm USB transport protocol definitions and per-device state.
- Key symbols: same message-type tags and boot command constants as classic USB, plus thinfirm-specific `if_usb_card` fields (`cmd_urb`, firmware state, timeout waitqueue), `fwheader`, `fwdata`, and `fwsyncheader`.
- Dependencies/integration: used by `libertas_tf/if_usb.c`; defines the bootloader-visible and runtime-visible state carried by the thinfirm USB path.
- Risks/study notes: protocol structs are part of the firmware download ABI; unlike the classic USB path, this transport separates command and data URBs explicitly via `cmd_urb` and `tx_urb`, which changes concurrency assumptions.
