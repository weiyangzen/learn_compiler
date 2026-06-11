# Research: sources/bpf-next/drivers/gpio/gpio-tn48m.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tn48m.c`
- Purpose: minimal Delta TN48M CPLD GPIO driver using the generic `gpio-regmap` helper.
- Important symbols/config: `struct tn48m_gpio_config`, two compatibles (`delta,tn48m-gpo` and `delta,tn48m-gpi`), per-instance `reg` property selects register base.
- Dependencies/integration: requires a parent regmap and registers either `reg_set_base` or `reg_dat_base` depending on directionality.
- Risks/study notes: instances are tiny and one-directional; failure to provide a parent regmap or the `reg` property aborts probe immediately.
