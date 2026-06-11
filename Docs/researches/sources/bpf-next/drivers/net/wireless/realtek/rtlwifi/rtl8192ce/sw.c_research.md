# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/sw.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/sw.c`
- Purpose: software-side module integration: module init parameters, firmware selection/request, rtlwifi HAL op registration, PCI ID table, and module metadata.
- Important symbols/configuration: `rtl92c_init_sw_vars()` initializes power-save/ASPM defaults, IRQ masks, receive/transmit config, allocates firmware buffer, and requests one of three firmware images based on chip cut; `rtl8192ce_hal_ops` binds chip-specific callbacks; `rtl92ce_hal_cfg` maps rtlwifi abstract registers/flags to hardware constants; `rtl92ce_mod_params` exposes `swenc`, `ips`, `swlps`, `fwlps`, `aspm`, `debug_*`; `rtl92ce_pci_ids` lists supported PCI device IDs.
- Dependencies: generic rtlwifi PCI core (`rtl_pci_probe`, `rtl_pci_disconnect`, suspend/resume ops), chip-specific `hw/phy/rf/dm/led/trx` units, firmware callback `rtl_fw_cb`.
- Integration role: this is the module’s composition root and binary-facing definition: it determines what code is registered with the kernel PCI and firmware subsystems.
- Risks: firmware choice is tightly tied to chip-version detection done earlier; hal-cfg map correctness is critical because the generic rtlwifi core dereferences these indices; many operations depend on functions outside this subset (`trx.o`, core PCI paths).
- Study notes: start here to understand how rtl8192ce plugs into the broader rtlwifi framework and what external entry points the kernel will call.
