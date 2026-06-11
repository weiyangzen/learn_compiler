# Research: sources/bpf-next/drivers/net/ethernet/microchip/encx24j600-regmap.c

Source group: `group-002588-0901da3d2caf`
Grouped report: `Docs/researches/groups/group-002588-0901da3d2caf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/encx24j600-regmap.c`
- **Purpose:** Regmap-backed SPI access layer for ENCX24J600 devices, including bank switching, SFR read/write/update helpers, and indirect PHY register access.
- **Important symbols/configuration:** Core helpers are `encx24j600_switch_bank()`, `regmap_encx24j600_sfr_read()`, `regmap_encx24j600_sfr_update()`, `regmap_encx24j600_reg_update_bits()`, PHY accessors `regmap_encx24j600_phy_reg_read/write()`, and exported initializer `devm_regmap_init_encx24j600()`. Two bus/config pairs are built: one for general registers and one for PHY registers.
- **Dependencies:** Requires `struct encx24j600_context` from the main driver/header, SPI core, regmap, and `encx24j600_hw.h` opcode/register definitions. It assumes the context provides `spi`, `bank`, `mutex`, `regmap`, and `phymap`.
- **Integration role:** This file is a reusable transport/helper layer rather than the full network driver. It hides SPI opcode details, bank switching, register capability tables, and MII indirection so higher-level ENCX24J600 logic can use normal regmap APIs.
- **Risks and study notes:** Support is intentionally partial: many register ranges are rejected by `readable`, `writeable`, or `reg_update_bits`, and several “special” registers are translated into alternate SPI commands. PHY busy polling has no explicit timeout after the initial sleep, so a stuck device could spin in `cpu_relax()`. The regmap capability tables are dense and hardware-specific; when debugging access failures, these predicates are the first place to check.
