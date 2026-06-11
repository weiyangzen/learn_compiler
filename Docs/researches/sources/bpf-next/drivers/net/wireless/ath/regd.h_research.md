# Research: sources/bpf-next/drivers/net/wireless/ath/regd.h

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/regd.h`
- Purpose: Public regulatory definitions for ATH.
- Important symbols: `enum ctl_group`, CTL constants, country/regdomain flags, `struct country_code_to_enum_rd`, `enum CountryCode`, exported function prototypes.
- Dependencies/config: cfg80211/nl80211 and `ath.h`.
- Integration role: API/header for drivers using shared regulatory code; also defines the country-code namespace used by `regd_common.h`.
- Risks: Country enum is huge and ABI-like within the driver family; typo-level changes would break table lookups.
- Study notes: `COUNTRY_ERD_FLAG` and `WORLDWIDE_ROAMING_FLAG` are the key EEPROM encoding bits.
