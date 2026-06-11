# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcmsdh.c

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcmsdh.c`
- Purpose: SDIO transport glue for `brcmfmac`, covering probe/remove, CMD53 backplane access, packet I/O, scatter-gather, interrupts, suspend/resume, and WOWL-related power handling.
- Important symbols: interrupt registration (`brcmf_sdiod_intr_register/unregister`), backplane window management (`brcmf_sdiod_set_backplane_window`), packet transfer helpers (`recv/send_buf`, `recv/send_pkt`, `sglist_rw`, `ramrw`), freezer logic for suspend, and the `sdio_driver` probe/remove/PM ops.
- Dependencies/integration: binds `struct sdio_func` to `struct brcmf_bus` / `struct brcmf_sdio_dev`, delegates core protocol handling to `brcmf_sdio_*`, and relies on MMC/SDIO APIs plus ACPI/runtime-PM behavior.
- Risks: this is highly stateful transport code with many concurrency edges: OOB vs in-band IRQs, host-claimed sections, backplane window updates, suspend freezer coordination, and modular reprobe paths when power is cut.
- Study notes: understand it in layers: device discovery, interrupt setup, memory/data transfer primitives, then PM/suspend behavior.
