# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/sw.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192du/sw.c`
- Purpose: RTL8192DU software/driver glue. It initializes per-device state, shares cross-interface resources for dual-interface USB devices, defines HAL ops/config, registers USB IDs, and requests firmware asynchronously.
- Important symbols/config: `rtl92du_init_shared_data()` allocates or shares `curveindex_{2g,5g}` and two mutexes between the two USB interfaces; `rtl92du_init_sw_vars()` seeds DM/PSC defaults, allocates `pfirmware`, and requests `rtlwifi/rtl8192dufw.bin`. `rtl8192du_hal_ops`, `rtl92du_mod_params`, `rtl92du_interface_cfg`, and `rtl92du_hal_cfg` define the driver’s integration contract.
- Dependencies: USB core, rtlwifi common framework, many rtl8192d-common helpers, and local PHY/DM/HW/TRX/LED modules.
- Integration role: central registration point for the RTL8192DU driver; this is where PHY/TRX functions become active through `rtl_hal_ops`.
- Risks: shared-data ownership is subtle because both interfaces may point to the same allocations and mutexes; cleanup depends on detecting whether the peer interface still exists. Firmware loading is async, so code must tolerate partially initialized state until the callback runs.
- Study notes: start with `rtl92du_init_sw_vars()` and `rtl8192du_hal_ops`; they show which local functions matter at runtime. Then inspect the shared-data init/deinit pair to understand dual-interface lifetime.
