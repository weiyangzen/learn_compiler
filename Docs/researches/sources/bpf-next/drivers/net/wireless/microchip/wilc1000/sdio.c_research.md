# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/sdio.c

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/sdio.c`
- Purpose: SDIO transport/backend for the WILC1000/WILC3000 driver; implements probe/remove, suspend/resume, SDIO register/block I/O, interrupt handling, and exports a `wilc_hif_func` vtable consumed by core WLAN code.
- Important symbols: `wilc_sdio`, `sdio_cmd52`, `sdio_cmd53`, `wilc_sdio_cmd52/cmd53`, `wilc_sdio_init/deinit`, `wilc_sdio_read_reg/write_reg`, `wilc_sdio_read/write`, `wilc_hif_sdio`. Device binding is via `wilc_sdio_ids`, OF match `"microchip,wilc1000"`, and `module_sdio_driver`.
- Dependencies/integration: depends on MMC/SDIO APIs, clock API, OF IRQ lookup, and core WILC entry points from `netdev.h`/`cfg80211.h` such as `wilc_cfg80211_init`, `wilc_get_chipid`, `wilc_handle_isr`, `host_sleep_notify`, `host_wakeup_notify`.
- Risks/study notes: `wilc_sdio_probe()` calls `wilc_sdio_init(wilc, false);` and ignores its return value; `resume` parameter is unused in `wilc_sdio_init`; several helper paths (`wilc_sdio_read_size`, `wilc_sdio_read_int`) ignore `cmd52` return codes; block transfers align size to 4 bytes, so callers must tolerate padded I/O.
