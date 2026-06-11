# Research: sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/mac.h

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/purelifi/plfxlc/mac.h`
- Purpose: declarations and shared structures for pureLiFi mac80211 glue.
- Important symbols: rate encoding macros, `struct plfxlc_ctrlset`, `struct plfxlc_header`, `struct tx_status`, `struct beacon`, `struct plfxlc_mac`, helper casts like `plfxlc_hw_mac()`.
- Dependencies/integration: ties together mac80211 state, `plfxlc_chip`, USB interrupt buffer sizing, and TX header format used by `mac.c`/`usb.c`.
- Risks/study notes: packed overlay `struct plfxlc_header` is only safe if callers respect its exact wire layout; good companion to `intf.h` for understanding host-to-device packet framing.
