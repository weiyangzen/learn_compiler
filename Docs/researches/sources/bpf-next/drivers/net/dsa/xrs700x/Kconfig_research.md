# Research: sources/bpf-next/drivers/net/dsa/xrs700x/Kconfig

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/xrs700x/Kconfig`
- Purpose: build-time configuration for the XRS700x DSA driver family.
- Important symbols/configuration: `NET_DSA_XRS700X` is the common core; `NET_DSA_XRS700X_I2C` and `NET_DSA_XRS700X_MDIO` are bus frontends. Core selects `NET_DSA_TAG_XRS700X` and `REGMAP`; I2C frontend additionally selects `REGMAP_I2C`.
- Dependencies/integration: ties the driver to `NET_DSA`, and for I2C mode also to `I2C`.
- Risks: none in logic; the main study value is understanding that bus transports are split from the shared core.
- Study notes: the symbol naming is slightly inconsistent in help text (`XRS7000X` vs `XRS700X`), but the structure is standard DSA core/frontend layering.
