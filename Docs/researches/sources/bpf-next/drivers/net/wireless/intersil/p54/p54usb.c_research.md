# Research: sources/bpf-next/drivers/net/wireless/intersil/p54/p54usb.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/intersil/p54/p54usb.c`
- Purpose: USB transport driver for Prism54 devices, handling device ID matching, firmware loading/reset, URB lifecycle, suspend/reset hooks, and transport-specific TX/RX paths for two hardware families (`NET2280`, `3887`).
- Important symbols: `p54u_table`, `p54u_fwlist`, `p54u_rx_cb`, `p54u_tx_lm87`, `p54u_tx_net2280`, `p54u_upload_firmware_3887`, `p54u_upload_firmware_net2280`, `p54u_probe`, `p54u_disconnect`, `p54u_resume`, `p54u_driver`.
- Dependencies: Linux USB core, firmware loader, mac80211, and common p54 logic (`p54_parse_firmware`, `p54_rx`, `p54_read_eeprom`, `p54_register_common`). Header contracts come from `p54usb.h`, `p54.h`, `lmac.h`.
- Integration role: this is the bus glue between USB endpoints/register shims and shared Prism54 MAC/firmware code. It converts device-specific framing into the common `p54_*` APIs.
- Risks: heavy dependence on undocumented firmware/bridge behavior; multiple TODOs around unreliable stop/reset. Firmware upload paths are timing-sensitive, escape data in-band for 3887, and manipulate bridge/device registers directly for NET2280. Async firmware callback must avoid use-after-free; code explicitly warns about that.
- Study notes: hardware type detection is endpoint-count based rather than USB ID based; transport headroom is adjusted dynamically so common TX code can prepend the right transport header.
