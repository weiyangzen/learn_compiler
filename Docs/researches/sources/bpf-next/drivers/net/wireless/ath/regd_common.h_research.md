# Research: sources/bpf-next/drivers/net/wireless/ath/regd_common.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/regd_common.h`
- Purpose: Static data tables backing ATH regulatory logic.
- Important symbols: `enum EnumRd`, `regDomainPairs[]`, `allCountries[]`.
- Dependencies/config: Included by `regd.c`.
- Integration role: Maps EEPROM regdomain values to CTL groups and ISO country codes; `regd.c` searches these arrays extensively.
- Risks: Table-driven policy means bad entries silently produce wrong regulatory behavior. The file includes comments noting ambiguity, e.g. ETSI3_ETSIA CTL mapping.
- Study notes: `WORLD = 0x0199` is treated specially by world-regdomain logic; multiple country codes alias the same regdomain.
