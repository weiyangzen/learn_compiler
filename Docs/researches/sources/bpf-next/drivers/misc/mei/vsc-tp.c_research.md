# Research: sources/bpf-next/drivers/misc/mei/vsc-tp.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/vsc-tp.c`
- Purpose: SPI-based transport layer for Intel Visual Sensing Controller, including packet framing, CRC, wakeup/reset GPIO choreography, IRQ handling, child platform-device creation, and exported transfer helpers.
- Important symbols: packet constants (`VSC_TP_PACKET_SYNC`, `VSC_TP_MAX_MSG_SIZE`, `VSC_TP_MAX_XFER_COUNT`), `struct vsc_tp_packet_hdr`, private `struct vsc_tp`, exported APIs `vsc_tp_xfer()`, `vsc_tp_rom_xfer()`, `vsc_tp_reset()`, `vsc_tp_need_read()`, callback registration, IRQ enable/disable/synchronize.
- Dependencies: SPI core, ACPI GPIO mappings, IRQ/workqueue primitives, CRC32, `vsc-tp.h`.
- Integration role: low-level transport service for both the firmware loader and the MEI-over-VSC adapter; probe also instantiates a platform child `"intel_vsc"` and passes the `struct vsc_tp *` via platform data.
- Protocol details: normal transfers use little-endian packet headers plus CRC over header+payload; ROM transfers are big-endian raw block exchanges; wakeup uses GPIO handshake and an interrupt-backed wait queue.
- Risks: `vsc_tp_xfer()` writes CRC with `sizeof(pkt)` instead of `sizeof(pkt->hdr)`, which is suspicious because `pkt` is a pointer, not the packet header size; helper state machines around re-syncing on `VSC_TP_PACKET_SYNC` and multi-transfer reassembly are fragile; comment in header says callbacks run in interrupt context, but implementation invokes them from scheduled work.
- Study notes: read this with `platform-vsc.c` and `vsc-fw-loader.c`; it is the transport foundation those layers assume.
