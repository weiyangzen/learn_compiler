# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.h`
- Purpose: public header for the two PMU helpers.
- Key symbols: `si_pmu_fast_pwrup_delay()` and `si_pmu_measure_alpclk()`.
- Dependencies/integration: includes `types.h` for forward declarations and basic types; meant to be consumed by brcmsmac core code needing PMU timing/frequency data.
- Risks/study notes: the interface is intentionally tiny; semantics such as `0` meaning “cannot measure” are only evident from the `.c` implementation.
