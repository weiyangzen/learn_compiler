# Research: sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_intf.c

Source group: `group-003350-9a9c555e0cfb`
Grouped report: `Docs/researches/groups/group-003350-9a9c555e0cfb_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/os_dep/sdio_intf.c`
- Purpose: SDIO bus binding layer for RTL8723BS; registers the `sdio_driver`, probes/removes devices, initializes `dvobj`/adapter/netdev state, and handles PM suspend/resume hooks.
- Important symbols/configuration: `sdio_ids`, `rtl8723bs_sdio_driver`, IRQ glue (`sd_sync_int_hdl`, `sdio_alloc_irq/free_irq`), bus init/deinit (`sdio_init/deinit`, `sdio_dvobj_init/deinit`), adapter bring-up/teardown (`rtw_sdio_if1_init/deinit`), probe/remove, `rtw_sdio_suspend/resume`.
- Dependencies/integration: composes `devobj_init()`/`rtw_init_netdev()`/`rtw_init_drv_sw()`/`rtw_wdev_alloc()` from OS core, then binds SDIO host operations and HAL ops. `sdio_ops_linux.c` provides the actual SDIO register/data primitives used below this layer.
- Integration role: hardware entry point from the Linux SDIO subsystem into the driver’s adapter model.
- Risks: probe error unwinding is multi-stage and sensitive to partially initialized `wdev`/`pnetdev`/HAL state. Resume assumes `rtw_resume_common()` succeeds and only refreshes `last_scan_time` afterward. Removal tests for surprise removal via a direct SDIO read.
- Study notes: follow `rtw_drv_init()` and `rtw_dev_remove()` end-to-end; they show the real ownership graph between SDIO func, `dvobj_priv`, adapter, netdev, and wiphy.
