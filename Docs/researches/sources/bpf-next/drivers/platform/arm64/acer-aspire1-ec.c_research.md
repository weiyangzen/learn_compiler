# Research: sources/bpf-next/drivers/platform/arm64/acer-aspire1-ec.c

Source group: `group-003070-6250ee339a04`
Grouped report: `Docs/researches/groups/group-003070-6250ee339a04_research.md`

## `sources/bpf-next/drivers/platform/arm64/acer-aspire1-ec.c`
Acer Aspire 1 EC driver over I2C: it handles EC event IRQs, battery/AC `power_supply` reporting, lid switch input, a USB-C DP HPD bridge, and a `fn_lock` sysfs attribute. Important symbols are the RAM offsets/event IDs, `aspire_ec_irq_handler()`, `aspire_ec_bat_psy_get_property()`, DRM bridge hooks, and `aspire_ec_probe()`. It integrates with I2C SMBus, input, power_supply, DRM bridge/HPD, and OF child-node discovery (`connector`). Risks/study notes: low-level RAM helpers ignore SMBus return codes entirely, so many failures become silent stale data; battery capacity division trusts `capacity_full`; keyboard/HPD setup writes fixed EC state during probe.
