# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/sw.c

Source group: `group-002873-dfb019c00ee7`
Grouped report: `Docs/researches/groups/group-002873-dfb019c00ee7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/sw.c`
Purpose: module glue for PCI driver registration, HAL ops wiring, software-variable initialization, firmware request setup, ASPM defaults, and module parameters.

Important symbols/configuration:
- `rtl8723e_init_aspm_vars`: establishes PCIe ASPM policy defaults and backdoor support mode.
- `rtl8723e_init_sw_vars`: initializes DM defaults, RCR/TCR defaults, interrupt masks, power-save options, firmware buffer allocation, firmware filename selection, and async `request_firmware_nowait`.
- `rtl8723e_deinit_sw_vars`: frees firmware buffer.
- `rtl8723e_hal_ops`: central vtable linking this chipset’s hardware/PHY/TRX/LED/BT callbacks into rtlwifi core.
- `rtl8723e_hal_cfg`: chipset descriptor mapping generic rtlwifi indices to RTL8723AE register/constants.
- `rtl8723e_mod_params`: module tunables for software crypto, IPS/LPS, ASPM, MSI, debug, watchdog.
- PCI/module boilerplate: `rtl8723e_pci_ids`, `module_pci_driver`, PM ops.

Dependencies:
- Pulls in virtually every local submodule plus rtlwifi core, BTC coexist, firmware common code.

Integration role:
- This file is the bridge from Linux PCI/module infrastructure into the RTL8723AE-specific implementation.
- `rtl8723e_hal_ops` defines the effective ABI of this driver within rtlwifi.

Risks:
- Firmware selection depends on `rtlhal->version`; if init order changes, wrong blob could be requested.
- `rtl8723e_get_btc_status` always returns `true`, so BT coexist hooks are treated as always present.
- Large `rtl8723e_hal_cfg.maps[]` table is easy to desynchronize from hardware/register definitions.

Study notes:
- Read this first if you want the subsystem topology: it shows which file implements which behavior.
- Module params here explain runtime configuration knobs affecting many code paths elsewhere.
