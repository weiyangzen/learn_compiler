# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_sdio.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/cw1200_sdio.c`
- SDIO transport frontend: wires the generic core to `sdio_func`, board platform data, GPIO power/reset, and IRQ subscription.
- `struct hwbus_priv` stores the SDIO function, core pointer, and resolved platform data. `cw1200_sdio_hwbus_ops` supplies bus operations used by the common core (`memcpy_fromio`, `memcpy_toio`, `lock`, `unlock`, `align_size`, `power_mgmt`).
- Probe flow is `cw1200_sdio_probe()` -> enable SDIO function -> subscribe IRQ -> `cw1200_core_probe()`. Module init/exit also powers hardware on/off around driver registration.
- Depends on MMC/SDIO APIs, GPIO consumer APIs, platform data from `<linux/platform_data/net-cw1200.h>`, and the generic CW1200 core/hwio layers.
- Integration role: this file is the SDIO-specific transport adapter; all firmware logic stays in the shared core.
- Risks/study notes: the code explicitly says it only supports one device per system, using global platform data and global GPIO state. `status = cw1200_sdio_irq_subscribe(self);` is immediately overwritten by `cw1200_core_probe()`, so IRQ subscription failures are not propagated cleanly.
