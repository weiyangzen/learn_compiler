# Research: sources/bpf-next/drivers/mfd/bd9571mwv.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/bd9571mwv.c`
- Purpose: common I2C MFD core for ROHM BD9571MWV-M and BD9574MWF-M PMICs with per-product regmap and IRQ policy.
- Important symbols: separate readable/writable/volatile tables and `regmap_config`s for each product, shared `bd9571mwv_irqs[]`, `bd957x_identify()`, `bd9571mwv_probe()`.
- Dependencies/config: initial product detection uses raw SMBus read of `PRODUCT_CODE`; afterward probe selects regmap config, IRQ chip, and child cells (`*-regulator`, `*-gpio`).
- Integration role: identifies which PMIC variant is present, initializes matching regmap, validates vendor/product/revision registers, installs regmap-irq, then registers children in the IRQ domain.
- Risks: probe assumes `client->irq` is usable and passes it directly to `devm_regmap_add_irq_chip()`; first product-code read bypasses regmap and can fail before any richer diagnostics.
- Study notes: product-specific access tables differ noticeably, so subdriver expectations must match the chosen core variant.
