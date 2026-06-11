# Research: sources/bpf-next/drivers/power/supply/sbs-charger.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/sbs-charger.c`
- SBS-compliant smart-charger driver exposing a `POWER_SUPPLY_TYPE_MAINS` supply with `STATUS`, `PRESENT`, `ONLINE`, and `HEALTH`, backed by SMBus status register `0x13`.
- It uses a 16-bit little-endian `regmap`, stores the last charger status word, updates it either from IRQ or periodic delayed work, and translates charger-status bits such as battery present, AC present, inhibited charging, and temperature restriction flags.
- Integration/risk notes: if no IRQ exists it polls every 500 ms. There is a visible logic bug in `POWER_SUPPLY_PROP_HEALTH`: the `else` is attached only to the HOT check, so a COLD-only condition is overwritten back to `POWER_SUPPLY_HEALTH_GOOD`.
