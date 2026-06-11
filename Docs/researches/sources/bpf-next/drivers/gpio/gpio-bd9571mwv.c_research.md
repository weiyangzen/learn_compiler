# Research: sources/bpf-next/drivers/gpio/gpio-bd9571mwv.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-bd9571mwv.c`
- Purpose: small regmap-based GPIO driver for ROHM BD9571MWV-M / BD9574MWF-M, exposing two sleep-capable GPIO lines.
- Important symbols/config: direction and values live in separate PMIC registers (`BD9571MWV_GPIO_DIR`, `_OUT`, `_IN`); `direction_output()` writes the initial output level before setting direction; platform ID table distinguishes supported chip names but the visible logic is shared.
- Dependencies/integration/risk/study notes: depends on parent regmap and MFD child platform device; comment notes interrupts are not supported; error handling is minimal and `regmap_update_bits()` return values in direction setters are ignored, so that is one concrete point to verify if auditing robustness.
