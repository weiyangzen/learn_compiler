# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/fwio.c

Source group: `group-002823-179c04333f3c`
Grouped report: `Docs/researches/groups/group-002823-179c04333f3c_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/fwio.c`
Purpose: firmware-image parsing and firmware control/OID command builders for Prism54. Important symbols: `p54_parse_firmware()` discovers firmware interface/version/capabilities and sizes queue limits; `p54_alloc_skb()` allocates control frames; many `p54_*` helpers build specific control messages (`download_eeprom`, `setup_mac`, `scan`, `set_leds`, `set_edcf`, `set_ps`, `upload_key`, `fetch_statistics`, `set_groupfilter`, etc.). Integration role: this is the protocol layer between mac80211-side state in `p54_common` and the LMAC firmware mailbox/control interface described in `lmac.h`. Risks/study notes: command payloads vary by firmware version and RF frontend; scan/channel setup is especially calibration-sensitive, and control frame allocation refuses oversized frames or a heavily backed-up pending queue.
