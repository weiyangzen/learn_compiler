# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.c

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/pmu.c`
- Purpose: provides small PMU helpers for power-up timing and ALP clock measurement.
- Key symbols: `si_pmu_fast_pwrup_delay()` returns chip-specific transition delays, overriding `PMU_MAX_TRANSITION_DLY` for BCM43224/43225/4313; `si_pmu_measure_alpclk()` measures ALP using `pmu_xtalfreq` when PMU rev >= 10 and external LPO is available.
- Dependencies/integration: uses BCMA core MMIO (`bcma_read32/write32`), chip ID/PMU revision helpers from `aiutils.h`, and register layout/macros from `chipcommon.h`, `brcm_hw_ids.h`, and `soc.h`.
- Risks/study notes: ALP measurement depends on external LPO availability and a timed latch/udelay sequence; the function returns `0` for unsupported PMU revisions or unavailable LPO, so callers must treat `0` as “unknown/unsupported,” not necessarily “0 KHz.”
