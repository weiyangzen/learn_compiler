# Research: sources/bpf-next/drivers/char/dsp56k.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/dsp56k.c`
- Purpose: Atari DSP56001 character driver handling firmware bootstrap/upload and host-port word-oriented I/O.
- Important symbols: `dsp56k_upload()` loads `dsp56k/bootstrap.bin` then user binary, `handshake`/`tx_wait`/`rx_wait` macros drive polling transfers, `dsp56k_ioctl()` implements upload/word-size/host-flag/host-command ABI, `dsp56k_open()` enforces single-user access.
- Dependencies: Atari hardware globals (`dsp56k_host_interface`, `sound_ym`), firmware loader, platform device created only to satisfy `request_firmware()`, major `DSP56K_MAJOR`, ABI from `<asm/dsp56k.h>`.
- Integration role: Old-style `register_chrdev` driver plus class/device node; provides low-level DSP bootstrap and mailbox access for userspace tools.
- Risks: Extensive macro-based control flow obscures error paths; many `get_user`/`put_user` results inside transfer macros are ignored; no `llseek` semantics beyond noop; firmware bootstrap length must be multiple of 3 bytes.
- Study notes: `tx_wsize`/`rx_wsize` control framing as 8/16/24/32-bit host words; upload path hard-caps user payload at `3*64*1024`.
