# Research: sources/bpf-next/drivers/media/usb/ttusb-budget/dvb-ttusb-budget.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-budget/dvb-ttusb-budget.c`
- Purpose: DVB USB driver for Technotrend/Hauppauge Nova-USB devices, covering firmware boot, command/I2C tunneling, isochronous mux-stream reception, demux integration, LNB control, and per-product frontend attachment.
- Important symbols: USB transfer sizing (`ISO_BUF_COUNT`, `FRAMES_PER_ISO_BUF`, `ISO_FRAME_SIZE`), firmware name `ttusb-budget/dspbootcode.bin`, command sizes `MAX_SEND` / `MAX_RCV`, core state `struct ttusb`, and many tuner/frontend config blocks for DVB-S/C/T variants.
- Integration role: `ttusb_probe()` allocates device state, sets up interfaces/pipes, allocates iso URBs, initializes the controller and DSP, registers DVB adapter + I2C adapter + demux/net, then attaches the appropriate frontend in `frontend_init()`. Active feeds program TTUSB channels and start isochronous transport.
- Dependencies: Linux USB/I2C/DVB frameworks, firmware loader, and frontend drivers such as `stv0299`, `tda1004x`, `ves1820`, `stv0297`, `cx22700`, `tda8083`, plus optional `lnbp21`.
- Risks: `ttusb_cmd()` appears to copy in the wrong direction (`memcpy(data, ttusb->send_buf, len)`) before sending `ttusb->send_buf`, which would overwrite the caller buffer rather than populate the outbound command buffer. Stream parsing is highly stateful (`mux_state`, `muxpack_len`, checksums, counter continuity), so any framing bug or short read can desynchronize the whole mux parser.
- Study notes: hardware-section filtering and some tone/DiSEqC support are intentionally compiled out or incomplete. The receive path parses a proprietary mux format and ultimately feeds software demux via `dvb_dmx_swfilter_packets()`, so `ttusb_process_frame()` / `ttusb_process_muxpack()` are the key protocol-decoding functions.
