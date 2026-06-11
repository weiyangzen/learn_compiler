# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/chipcommon.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/chipcommon.h`
- Purpose: register map and bit definitions for the Broadcom ChipCommon core, including PMU register block used by brcmsmac.
- Key symbols: `struct chipcregs` MMIO layout; `CHIPCREGOFFS(field)`; chip ID/capability/PMU bit masks; `PMU_MAX_TRANSITION_DLY`; save/restore and retention-related definitions.
- Dependencies/integration: included by PMU and SoC-facing code performing BCMA MMIO against ChipCommon.
- Risks/study notes: layout correctness is ABI-critical for MMIO; many fields are revision-dependent and comments encode those constraints, so blindly accessing registers by corerev/pmurev would be risky.
