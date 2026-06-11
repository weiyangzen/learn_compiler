# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.h

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.h`
- Purpose: small transport header defining USB bus state and request structures shared by the USB backend.
- Important symbols/config: `enum brcmf_usb_state` captures transport lifecycle (`DOWN`, download fail/done, `UP`, `SLEEP`); `struct brcmf_usbdev` is the public USB bus object seen by common bus code; `struct brcmf_usbreq` binds an URB to its skb and owner.
- Dependencies/integration: depends on `struct brcmf_bus`, `urb`, `sk_buff`, and the private `brcmf_usbdev_info` declared in `usb.c`; `brcmf_usbdev` is embedded first in `brcmf_usbdev_info`.
- Risks: ownership split between public `brcmf_usbdev` and private `brcmf_usbdev_info` means ordering matters; comment “MUST BE FIRST” in `usb.c` is ABI-like layout coupling.
- Study notes: read this with `usb.c`; almost every queue/control/data path manipulates `brcmf_usbreq`.
