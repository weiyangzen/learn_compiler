# Research: sources/bpf-next/drivers/phy/intel/phy-intel-keembay-usb.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/intel/phy-intel-keembay-usb.c`
- Purpose: Keem Bay USB PHY driver that powers up the USB subsystem clocks, releases PHY/core reset, waits for SRAM init completion, and readies the DWC3 core.
- Important symbols/configuration: `struct keembay_usb_phy`, `keembay_usb_clocks_on()`, `keembay_usb_core_off/on()`, `keembay_usb_phys_on()`, `keembay_usb_phy_init()`. The probe path already enables subsystem clocks and core reset release before consumers run.
- Dependencies/integration: Two MMIO-backed regmaps (`cpr-apb-base`, `slv-apb-base`), generic PHY, DWC3/core side effects, and register polling for `PHY0_SRAM_INIT_DONE_MASK`.
- Risks/study notes: The driver has only `.init`; no matching power-off path is implemented. Probe mutates global USB subsystem state, so the PHY is not an isolated per-consumer resource.
