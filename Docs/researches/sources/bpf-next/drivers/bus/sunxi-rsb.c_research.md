# Research: sources/bpf-next/drivers/bus/sunxi-rsb.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/sunxi-rsb.c`
- Purpose: full Allwinner RSB controller and bus core. It implements controller transfer logic, runtime-address assignment, a custom Linux bus for RSB slave devices, regmap support, PM, and DT-driven child enumeration.
- Important symbols: `struct sunxi_rsb`, custom `sunxi_rsb_bus`, `_sunxi_rsb_run_xfer()`, `sunxi_rsb_{read,write}()`, `sunxi_rsb_init_device_mode()`, hardcoded `sunxi_rsb_addr_maps[]`, `sunxi_rsb_device_create()`, and `__devm_regmap_init_sunxi_rsb()`.
- Dependencies/integration: integrates clock/reset/IRQ/runtime PM with a custom bus model, OF child scanning, and regmap. Child drivers register through `sunxi_rsb_driver_register()` and speak via runtime addresses, not DT hardware addresses.
- Risks/study notes: runtime-address support is hardcoded to a small known-device map rather than dynamically allocated from hardware capacity; system sleep and runtime PM both manipulate clock state, so reference-count consistency matters; child registration happens even if the earlier STRA programming failed for some siblings, so bus contents can be partially valid.
