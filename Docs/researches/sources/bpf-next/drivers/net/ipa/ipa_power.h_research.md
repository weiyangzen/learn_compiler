# Research: sources/bpf-next/drivers/net/ipa/ipa_power.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_power.h`
- Declares power-management entry points and exposes `ipa_pm_ops` to the platform driver.
- Important symbols: `ipa_core_clock_rate()` is consumed by endpoint HOL-block timer encoding for pre-v4.5 hardware; `ipa_power_retention()` is used for crash/power-collapse policy; `ipa_power_init()/exit()` create and destroy the power-management block.
- Study notes: header is intentionally minimal because most PM behavior is driven through `dev_pm_ops`.
