# Research: sources/bpf-next/drivers/media/usb/dvb-usb/nova-t-usb2.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/nova-t-usb2.c`
- Purpose: Hauppauge WinTV-NOVA-T USB2 driver built on the shared `dibusb` stack, with device-specific RC decoding and MAC extraction.
- Important symbols: `rc_map_haupp_table`, `nova_t_rc_query()`, and `nova_t_read_mac_address()`.
- Integration role: almost all transport/frontend/tuner logic is delegated to `dibusb` helpers via property hooks (`dibusb2_0_streaming_ctrl`, `dibusb_pid_filter`, `dibusb_dib3000mc_frontend_attach`, etc.); this file mainly supplies product IDs and per-device quirks.
- RC handling: polls a vendor command through `dvb_usb_generic_rw()`, decodes Hauppauge RC5-like framing, and uses `dibusb_device_state` repeat/toggle tracking to suppress spurious repeats.
- MAC handling: hard-codes OUI `00:0d:fe` and reads only the final three bytes from guessed EEPROM offsets 136..138.
- Risks: the comment admits a firmware bug where old keys may be repeated, and the MAC logic is described as “a complete guess,” so both behaviors are device-fragile.
