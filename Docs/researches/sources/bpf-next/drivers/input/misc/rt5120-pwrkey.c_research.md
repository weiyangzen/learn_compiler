# Research: sources/bpf-next/drivers/input/misc/rt5120-pwrkey.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/rt5120-pwrkey.c`
Richtek RT5120 power-key driver with named press/release IRQs but a shared threaded handler that reads PMIC interrupt status over `regmap`. Key symbols are `struct rt5120_priv`, `RT5120_REG_INTSTAT`, `RT5120_PWRKEYSTAT_MASK`, and `rt5120_pwrkey_handler()`, which infers pressed state by negating the status bit. Dependencies are parent `regmap`, platform IRQ names `"pwrkey-press"`/`"pwrkey-release"`, and input core. Integration is conventional PMIC child-driver structure; main risk is that both IRQs trust a status register snapshot rather than the IRQ identity.
