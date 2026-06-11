# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/soc.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/soc.h`
- Purpose: defines a few shared SoC/core-control status flags.
- Key symbols: `SI_ENUM_BASE_DEFAULT`, common core control flags `SICF_*`, and common core status flags `SISF_*`.
- Dependencies/integration: used by low-level core-reset/clock/power code such as PMU or bus/core management.
- Risks/study notes: tiny header, but values are hardware-facing and must match actual core register semantics exactly.
