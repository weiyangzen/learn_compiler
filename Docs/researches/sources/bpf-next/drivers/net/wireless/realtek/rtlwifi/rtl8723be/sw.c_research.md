# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/sw.c

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/sw.c`
- Purpose: PCI driver/software glue for RTL8723BE. It initializes software defaults, firmware loading, ASPM/LPS policy, HAL ops, module parameters, PCI IDs, and module registration.
- Important symbols/config: `rtl8723be_init_sw_vars`, `rtl8723be_deinit_sw_vars`, `rtl8723be_hal_ops`, `rtl8723be_hal_cfg`, `rtl8723be_mod_params`, `rtl8723be_pci_ids`. Notable defaults: firmware buffer `0x8000`, default firmware `"rtlwifi/rtl8723befw_36.bin"`, alt firmware `"rtlwifi/rtl8723befw.bin"`, `aspm_support=1`, `fwctrl_lps=true`.
- Dependencies/integration: wires this chip into the generic rtlwifi PCI framework via `rtl_pci_probe`/`rtl_pci_disconnect`, maps generic HAL register indices to `reg.h` values, and points common callbacks at `rtl8723com` helpers and local TX/RX/PHY/HW functions.
- Risks/study notes: `rtl8723be_get_btc_status()` is a stub that always returns `true`, so coexistence readiness is not actually probed here. Firmware load is asynchronous via `request_firmware_nowait`; error returns are plain `1`, not detailed errno values, which reduces diagnosability.
