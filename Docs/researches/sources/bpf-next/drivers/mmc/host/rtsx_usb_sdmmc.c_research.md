# Research: sources/bpf-next/drivers/mmc/host/rtsx_usb_sdmmc.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/rtsx_usb_sdmmc.c`
- Purpose: Realtek USB SD/MMC host driver using the `rtsx_usb` command transport instead of PCI DMA primitives.
- Important symbols/configuration: `struct rtsx_usb_sdmmc` tracks USB controller handle, clock/timing state, card/OCP state, and optional LED class device. Request execution is synchronous in `sdmmc_request()`, with helpers `sd_send_cmd_get_rsp()`, `sd_rw_multi()`, `sd_normal_rw()`, `sd_read_data()`, and `sd_write_data()`. Tuning uses `sd_change_phase()` and `sd_tuning_rx()`. Power state is explicit in `host->power_mode` and manipulated through `sd_set_power_mode()`.
- Dependencies: MMC core, USB core, PM runtime, `rtsx_usb_*` register/data helpers, scatterlist helpers, and optionally LED class support under `RTSX_USB_USE_LEDS_CLASS`.
- Integration role: Exposes a USB-attached card reader as an MMC host. Probe retrieves the parent `rtsx_ucr`, initializes host capabilities, optionally registers a per-host LED, and adds runtime PM hooks. Runtime PM resume forces polling and triggers card redetection.
- Risks: Card presence and over-current state are cached in `host->card_exist`/`host->ocp_stat`, so stale status can affect request rejection paths. Multi-block transfers are treated specially based on block alignment and command opcode; non-512-byte paths fall back to bounce-buffer style single-block logic. Removal completes outstanding requests but does not have the PCI worker separation, so host state races are more timing-sensitive.
- Study notes: The USB driver mirrors much of the PCI protocol logic, but uses USB bulk pipes and EP0 register access. Watch the LED work item: it runtime-resumes the device before toggling LEDs and skips changes when power is off.
