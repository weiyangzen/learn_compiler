# Research: sources/bpf-next/drivers/phy/lantiq/phy-lantiq-rcu-usb2.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/lantiq/phy-lantiq-rcu-usb2.c`
- Purpose: USB 1.1/2.0 PHY driver for Lantiq XWAY-family SoCs using the RCU/syscon block for host-mode and analog tuning control.
- Important symbols/configuration: `struct ltq_rcu_usb2_priv`, `struct ltq_rcu_usb2_bits`, per-SoC bitfield tables, `ltq_rcu_usb2_phy_init()`, `ltq_rcu_usb2_phy_power_on/off()`, `ltq_rcu_usb2_of_parse()`.
- Dependencies/integration: Parent syscon regmap, clock gate named `phy`, shared `ctrl` reset, optional `phy` reset, and OF-register-derived offsets for the PHY and optional ANA CFG1 registers.
- Risks/study notes: Register offsets are parsed from `reg` cells rather than fixed macros, so DT correctness is critical. Endianness bits are forced to host big-endian mode for DMA-facing logic, which is a platform contract rather than generic USB behavior.
