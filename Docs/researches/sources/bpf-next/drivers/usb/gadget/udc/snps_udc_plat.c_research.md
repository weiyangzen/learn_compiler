# Research: sources/bpf-next/drivers/usb/gadget/udc/snps_udc_plat.c

Source group: `group-003430-340395d7a3b2`
Grouped report: `Docs/researches/groups/group-003430-340395d7a3b2_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/snps_udc_plat.c`
- Purpose: platform-driver wrapper for the Synopsys UDC core on Broadcom-style SoCs. It discovers MMIO/IRQ/PHY resources from DT, optionally binds extcon-based cable state, initializes DMA pools, and delegates controller logic to `snps_udc_core.c`.
- Important symbols/configuration: `udc_plat_probe()` maps resources and powers the PHY; `start_udc()`/`stop_udc()` translate extcon/PM state into core connect-disconnect behavior; `usbd_connect_notify()` schedules `drd_work`; `udc_plat_suspend()/resume()` integrate system sleep; `of_udc_match[]` lists supported compatibles.
- Dependencies: depends on `amd5536udc.h` plus exported core helpers such as `udc_basic_init()`, `udc_enable_dev_setup_interrupts()`, `udc_mask_unused_interrupts()`, `empty_req_queue()`, `init_dma_pools()`, `free_dma_pools()`, `udc_probe()`, and `udc_remove()`. Also depends on DT IRQ parsing, generic PHY, extcon, and platform managed-resource helpers.
- Integration role: supplies the per-platform `struct udc` instance and hardware mappings the core expects (`csr`, `regs`, `ep_regs`, FIFO addresses, `chiprev`, IRQ). This is the bus/SoC adaptation layer, not the protocol engine.
- Risks: remove path calls `free_dma_pools(dev)` unconditionally even though probe only allocates pools under `use_dma`. `udc_plat_remove()` and PM paths also unregister/extcon-query without checking whether extcon was actually present. `udc_plat_suspend()` calls `stop_udc()` twice when `EXTCON_USB` is active. `start_udc()` calls `udc_enable_dev_setup_interrupts()` before `udc_basic_init()`, so ordering should be checked against core register reinitialization expectations.
- Study notes: read this file together with the exported-symbol list in `snps_udc_core.c`; almost every nontrivial action here is orchestration around those helpers. The extcon notifier plus delayed work is the only asynchronous policy layer specific to this wrapper.
