# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/fwio.c`
- Handles firmware bootstrap: hardware-type detection, silicon revision probing, DPLL setup, wakeup sequencing, bootloader-based firmware download, and final switch from register/queue access mode into message mode.
- `cw1200_load_firmware()` is the public entry point. It reads config registers, infers hardware type via `cw1200_get_hw_type()`, selects silicon revision, performs sanity checks, and then calls `cw1200_load_firmware_cw1200()` for supported devices.
- `cw1200_load_firmware_cw1200()` drives the bootloader FIFO protocol using APB/AHB/register helpers from `hwio.h`, requests the appropriate firmware blob, streams it in `DOWNLOAD_BLOCK_SIZE` chunks, and waits for `DOWNLOAD_SUCCESS`.
- Depends on `hwio.h`, `hwbus.h`, `bh.h`, firmware-loading APIs, and firmware/blob naming from `fwio.h`.
- Integration role: this file is the pre-mac80211 bring-up path required before WSM startup indications can appear and before `main.c` can register hardware.
- Risks/study notes: support is deliberately incomplete; CW1X60 detection exists, but firmware load explicitly fails for CW1160/1260. The flow is sensitive to exact register semantics and bootloader status polling.
