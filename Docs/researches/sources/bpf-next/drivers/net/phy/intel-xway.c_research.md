# Research: sources/bpf-next/drivers/net/phy/intel-xway.c

Source group: `group-002694-cbbe4ea8f37b`
Grouped report: `Docs/researches/groups/group-002694-cbbe4ea8f37b_research.md`

## `sources/bpf-next/drivers/net/phy/intel-xway.c`
- Purpose: Intel/Lantiq XWAY PHY driver family with RGMII skew programming, interrupt handling, default LED programming, and flexible LED hw-control exposure through phylib LED APIs.
- Important symbols/config: `xway_internal_delay[]` maps index to picoseconds; `xway_gphy_rgmii_init()` interprets `phy-mode` plus `phy_get_internal_delay()` values and warns if plain `rgmii` is used while straps still add delay. LED configuration spans standard register `XWAY_MDIO_LED` and many vendor MMD LED registers.
- Dependencies: phylib, OF child lookup for optional `leds` node, linkmode/bitfield helpers, and LED trigger/polarity abstractions.
- Integration role: `config_init()` masks interrupts, applies default LED setup unless DT supplies a `leds` subnode, clears pending IRQs, then configures RGMII delays. Different PHY revisions mainly differ in IDs and whether the 1.4 erratum workaround `xway_gphy14_config_aneg()` is applied.
- Risks: many vendor MMD writes in `xway_gphy_init_leds()` are unchecked after the first one. LED get/set logic is permissive and may not round-trip exactly for all combinations. Delay behavior intentionally preserves legacy strapped-delay behavior for plain `rgmii`, which can surprise users.
- Study notes: LED support is substantial here; `supported_triggers`, `xway_gphy_led_hw_control_set/get()`, and `xway_gphy_led_polarity_set()` define the userspace-visible LED ABI.
