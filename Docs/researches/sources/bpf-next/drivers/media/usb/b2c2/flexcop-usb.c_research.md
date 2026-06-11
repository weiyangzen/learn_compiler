# Research: sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/b2c2/flexcop-usb.c`
- Purpose: USB transport layer for FlexCop II/IIb/III digital TV devices. It handles register access, V8 memory/flash access, I2C-over-USB requests, isochronous transport reception, and FlexCop-core hookup.
- Important symbols: low-level control helpers `flexcop_usb_readwrite_dw()`, `flexcop_usb_v8_memory_req()`, `flexcop_usb_i2c_req()`; transport parser `flexcop_usb_process_frame()`; URB handlers `flexcop_usb_urb_complete()`, `flexcop_usb_transfer_init()/exit()`; driver entry points `flexcop_usb_probe()` / `disconnect()`.
- Dependencies/integration: plugs into common FlexCop core via function pointers (`read_ibi_reg`, `write_ibi_reg`, `i2c_request`, `get_mac_addr`, `stream_control`) and uses shared helpers like `flexcop_pass_dmx_packets()` and SRAM configuration functions from unseen common code.
- Risks: `flexcop_usb_stream_control()` is effectively a stub returning 0, so actual stream enable/disable policy appears delegated elsewhere or incomplete in this subset. Isochronous frame parsing assumes 190-byte encapsulation with `0xff` header and TS sync at byte 2; transport format deviations will drop data. Several control-message paths require exact transfer length equality and collapse all mismatch cases to `-EIO`.
- Study notes: probe chooses USB interface altsetting 1 and validates an isochronous IN endpoint at index 0; transfer init allocates one large coherent buffer shared across multiple ISO URBs.
