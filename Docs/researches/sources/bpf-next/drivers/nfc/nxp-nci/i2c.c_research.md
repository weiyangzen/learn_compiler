# Research: sources/bpf-next/drivers/nfc/nxp-nci/i2c.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nxp-nci/i2c.c`
- Purpose: I2C PHY for the NXP NCI core, including firmware mode switching.
- Important symbols: `struct nxp_nci_i2c_phy`, `nxp_nci_i2c_set_mode()`, `nxp_nci_i2c_write()`, dual read paths `nxp_nci_i2c_fw_read()` / `nxp_nci_i2c_nci_read()`, threaded IRQ handler.
- Dependencies: I2C, GPIO descriptors, ACPI GPIO mapping, NCI core, and the NXP firmware receive path.
- Integration role: toggles `enable` and `firmware` GPIOs to enter cold/NCI/FW modes, serializes IRQ-driven reads under `info_lock`, and routes frames either to `nci_recv_frame()` or `nxp_nci_fw_recv_frame()`.
- Risks: `gpiod_fw` is acquired with `devm_gpiod_get_optional()` but `nxp_nci_i2c_set_mode()` unconditionally calls `gpiod_set_value_cansleep()` on it; absence of the firmware GPIO can therefore break mode changes. A `hard_fault` sticks until returning to cold mode. `request_threaded_irq()` is unmanaged while most other resources are devm-managed.
- Study notes: `NXP_NCI_I2C_MAX_PAYLOAD` is just 32 bytes, so the firmware path depends on aggressive chunking in `firmware.c`.
