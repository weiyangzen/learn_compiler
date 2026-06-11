# Research: sources/bpf-next/drivers/net/mdio/mdio-ipq8064.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-ipq8064.c`
Purpose: Qualcomm IPQ8064 MDIO controller using regmap over an MMIO MAC block.

Important symbols/config: `MII_ADDR_REG_ADDR`, fixed `MII_CLKRANGE_250_300M`, busy polling helper, and special post-write delay for register 31 reads to avoid garbage data. The regmap disables internal locking because MDIO core locking already serializes accesses.

Dependencies/integration: Uses `devm_regmap_init_mmio()` and `of_mdiobus_register()`. Clause 22 only.

Risks/study notes: Hard-coded clock range assumes SoC clock context. The register-31 extra delay is a key quirk; missing it would cause intermittent stale reads.
