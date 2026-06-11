# Research: sources/bpf-next/drivers/media/usb/dvb-usb/vp702x-fe.c

Source group: `group-002252-d77760225504`
Grouped report: `Docs/researches/groups/group-002252-d77760225504_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/vp702x-fe.c`
- Purpose: frontend implementation for VP702x/Twinhan DST-like DVB-S devices, layered over USB register/command helpers from `vp702x.c`.
- Important symbols: `struct vp702x_fe_state`, `vp702x_fe_refresh_state()`, `vp702x_fe_set_frontend()`, `vp702x_fe_send_diseqc_msg()`, `vp702x_fe_set_tone()`, and `vp702x_fe_set_voltage()`.
- Frontend behavior: tuning encodes frequency and symbol rate into a proprietary 8-byte command with checksum; status/strength/SNR are read by polling vendor commands and tuner registers. LNB/tone/DiSEqC are controlled through cached `lnb_buf` commands.
- Integration role: `vp702x_fe_attach()` allocates a synthetic `dvb_frontend` instance rather than attaching an external demod driver, because hardware control remains embedded in device firmware.
- Risks: many DVB capabilities are emulated through opaque firmware commands, with little validation beyond checking returned bytes. Lock semantics are inverted (`st->lock == 0` means lock), which is easy to misread.
