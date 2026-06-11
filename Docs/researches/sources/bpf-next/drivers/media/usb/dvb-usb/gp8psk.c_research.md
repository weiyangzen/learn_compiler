# Research: sources/bpf-next/drivers/media/usb/dvb-usb/gp8psk.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/gp8psk.c`
- Purpose: driver for Genpix DVB-S USB devices, including firmware bootstrapping of an external BCM4500 demod/FPGA path and basic transport/RC support.
- Important symbols: `struct gp8psk_state` provides an 80-byte USB command buffer; `gp8psk_usb_in_op()`/`gp8psk_usb_out_op()` wrap vendor control transfers with `usb_mutex`; `gp8psk_load_bcm4500fw()` parses and downloads secondary firmware chunks through `dvb_usb_generic_write()`.
- Power/stream flow: `gp8psk_power_ctrl()` sequences 8PSK core boot, optional BCM4500 firmware load, LNB/interSil power, DVB mode selection, and transfer abort/reset. `gp8psk_streaming_ctrl()` maps directly to `ARM_TRANSFER`.
- Frontend integration: `gp8psk_fe_ops` exposes generic USB callbacks to `gp8psk-fe.c`; `gp8psk_frontend_attach()` selects rev1-specific behavior from the product ID.
- Device description: one `gp8psk_properties` instance defines Cypress FX2 firmware, one frontend, bulk streaming on endpoint `0x82`, and cold/warm USB IDs for several branded devices.
- Risks: power sequencing is product-ID specific and stateful; failure mid-sequence can leave the device partially initialized. The firmware parser trusts a `0xff` sentinel and chunk layout from firmware contents, so malformed firmware would fail late.
