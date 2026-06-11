# Research: sources/bpf-next/drivers/media/pci/bt8xx/bttv-cards.c

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/bttv-cards.c`
- Purpose: the central bt8xx board database plus a large collection of board-detection, EEPROM parsing, GPIO mux/audio/radio helpers, tuner/audio subdevice setup, chipset quirks, and special board unlock/bootstrap routines.
- Important symbols/configuration: module params (`card[]`, `pll[]`, `tuner[]`, `svhs[]`, `remote[]`, `audiodev[]`, `audiomux[]`, `gpiomask`, `audioall`, `autoload`, `triton1`, `vsfx`, `latency`); card ID table `cards[]`; board definition array `bttv_tvcards[]`; init flow `bttv_idcard`, `bttv_init_card1`, `bttv_init_card2`, `bttv_init_tuner`; many board-specific helpers such as `flyvideo_gpio`, `miro_pinnacle_gpio`, `hauppauge_eeprom`, `avermedia_eeprom`, `osprey_eeprom`, `gv800s_muxsel/init`, `kodicom4400r_muxsel/init`, `PXC200_muxsel/init`, `init_RTV24`, `init_PCI8604PW`, `pvr_boot`.
- Dependencies: `bttvp.h`, V4L2/I2C tuner and audio subdevice APIs, firmware loading, PCI helpers, TEA575x radio support, Bt848 register macros, and audio hook callbacks from `bttv-audio-hook.c`.
- Integration role: this file translates raw PCI subsystem IDs, EEPROM contents, and GPIO observations into a populated `struct bttv` policy: input topology, tuner type, radio/remote presence, GPIO audio routing, optional DVB flagging, subdevice probing, and hardware-specific initialization.
- Risks: heavy mutation of global/static configuration and in-place edits to `bttv_tvcards[]` for overrides make behavior order-dependent; many helpers rely on magic GPIO values or undocumented CPLD/microcontroller state machines; board detection frequently falls back to heuristics or user overrides, so wrong card typing can misroute GPIO, audio, or mux control.
- Study notes: for this subset, the most relevant architectural pattern is “data-driven board entry plus optional hook”; follow `bttv_idcard` to choose a board, then `bttv_init_card1/2` for side effects, then `bttv_init_tuner` and audio probing for device composition.
