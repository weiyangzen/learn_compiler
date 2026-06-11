# Research: sources/bpf-next/drivers/media/usb/ttusb-dec/ttusb_dec.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusb_dec.c`
- Purpose: USB/DVB driver for TTUSB DEC set-top-box-style devices, including firmware boot, command/result channels, isochronous PVA/section transport, PES-to-TS repackaging, DVB demux/net integration, and optional IR remote support.
- Important symbols: pipe numbers (`COMMAND_PIPE`, `RESULT_PIPE`, `IN_PIPE`, `OUT_PIPE`, `IRQ_PIPE`), packet sizing (`COMMAND_PACKET_SIZE`, `ARM_PACKET_SIZE`, `ISO_*`), model enum `TTUSB_DEC*`, packet parser state (`packet_state`, `packet_type`, `next_packet_id`), and remote key table `rc_keys[]`.
- Integration role: `ttusb_dec_probe()` sets model from USB ID, initializes USB paths and ISO/IRQ URBs, probes/boots the STB firmware if needed, registers DVB infrastructure, attaches a DVB-T or DVB-S frontend via `ttusbdecfe_*_attach()`, initializes filters/workqueues, switches the device to the streaming interface, and optionally enables IR.
- Dependencies: USB bulk/int/isoc transfers, firmware loader with CRC validation, DVB adapter/demux/dmxdev/net/frontend subsystems, Linux input layer for IR, and helper frontend shim in `ttusbdecfe.c`.
- Risks: several behaviors are firmware-protocol sensitive, especially command sequencing, interface switching, and packet parsing of custom PVA/section containers. The bottom-half queue stores copied ISO frames in a linked list processed by system workqueue; under sustained load, backlog growth is possible. Playback support is version-gated but not fully visible here.
- Study notes: `ttusb_dec_boot_dsp()` validates both a file CRC32 over the first 56 bytes and a whole-image CRC16 before uploading chunked DSP code. `ttusb_dec_process_pva()` is the key place where device-native PVA is either passed through or transformed into TS via `dvb_filter_pes2ts()` for audio/video feeds.
