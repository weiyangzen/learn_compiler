# Research: sources/bpf-next/sound/isa/sscape.c

Source group: `group-004231-ecf267dd196c`
Grouped report: `Docs/researches/groups/group-004231-ecf267dd196c_research.md`

## `sources/bpf-next/sound/isa/sscape.c`
Purpose: low-level driver for Ensoniq SoundScape ISA/PnP boards, combining board-control logic, AD1845/WSS codec setup, optional MPU-401, and firmware upload for the on-board processor.

Important symbols/config:
- Module params specify host `port`, codec `wss_port`, IRQs, two DMA channels, and joystick.
- `struct soundscape` persists resolved resources, board type (`MEDIA_FX`, `SSCAPE`, `SSCAPE_PNP`, `SSCAPE_VIVO`), chip pointer, MIDI state, and device pointer.
- Board control is split between host-mode I/O, GA register access (`GA_*`), DMA upload helpers, and firmware upload helpers (`sscape_upload_bootblock`, `sscape_upload_microcode`).
- `MODULE_FIRMWARE` declares bootblock and several `sndscape.coN` images.

Dependencies/integration:
- Creates codec side with `snd_wss_create/pcm/mixer/timer`; MIDI side with `snd_mpu401_uart_new` after firmware upload.
- ISA and PnP frontends both funnel into `create_sscape()`.
- PM resume reconfigures the board and reloads MIDI firmware if it had been enabled.

Risks/study notes:
- Firmware upload is essential for MIDI but not for basic codec detection; the driver has a split-brain architecture between WSS codec and SoundScape processor.
- Many helpers are explicitly “unsafe” and require external spinlock coverage; lock boundaries are central to correctness.
- Detection and configuration rely on undocumented magic values and port tests inherited from OSS.
- `dma2` is only required/used on some paths; understanding when AD1845 runs in single-DMA vs dual-DMA mode matters.
