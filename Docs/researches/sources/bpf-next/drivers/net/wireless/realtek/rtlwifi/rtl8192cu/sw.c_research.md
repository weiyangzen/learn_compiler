# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/sw.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/sw.c`
- Purpose: module glue for the RTL8192CU USB driver: firmware selection/loading, HAL ops table, USB interface config, module parameters, device ID table, and USB driver registration.
- Important symbols: `rtl92cu_init_sw_vars()` allocates firmware buffer and chooses firmware by chip cut; `rtl8192cu_hal_ops` wires the CU implementation surface; `rtl92cu_hal_cfg` declares register-map indirections and USB interface behavior; `rtl8192c_usb_ids[]` is the supported device list; `rtl8192cu_probe()` delegates to `rtl_usb_probe()`.
- Dependencies: everything converges here: shared rtlwifi core/USB/fw paths and all CU subsystems (`hw/mac/phy/rf/trx/dm/led`).
- Integration role: top-level module entrypoint and the single place that binds subsystem functions into the rtlwifi framework.
- Risks: firmware selection depends on `rtlhal.version`, so ordering with chip-version detection matters; large static USB ID table is maintenance-heavy; module parameters expose debug and software crypto toggles directly.
- Study notes: when tracing control flow, this file tells you which functions are actually live via HAL callbacks.
