# Research: sources/bpf-next/drivers/clk/mmp/pwr-island.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/pwr-island.c`
- Purpose: generic power-island wrapper around `generic_pm_domain` for MMP PMU registers.
- Important symbols: `struct mmp_pm_domain`; `mmp_pm_domain_power_on()` powers on, removes isolation (`0x100`), optionally pulses reset/clock-enable bits, then restores `after_power_on`; `mmp_pm_domain_power_off()` optionally skips disable when `MMP_PM_DOMAIN_NO_DISABLE` is set.
- Dependencies/integration: called from `clk-of-mmp2.c` to register GPU/audio/camera domains and expose them via `of_genpd_add_provider_onecell`.
- Risks/study notes: uses hardcoded isolation bit `0x100` for all domains; no status polling or delay after writes, so correctness depends on hardware tolerating fire-and-forget sequencing.
