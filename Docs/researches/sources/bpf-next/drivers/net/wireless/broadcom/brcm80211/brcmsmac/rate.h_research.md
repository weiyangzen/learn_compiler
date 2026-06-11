# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/rate.h`
- Purpose: publishes rate tables, ratespec bit layout, inline helpers for rate interpretation, and rate-set function prototypes.
- Key symbols: `struct brcms_mcs_info`; `RSPEC_*` bit masks; inline helpers such as `mcs_2_rate()`, `rspec_get_bw()`, `rspec2rate()`, `is_ofdm_rate()`, `is_cck_rate()`, `ofdm_phy2mac_rate()`, `cck_phy2mac_rate()`.
- Dependencies/integration: includes `d11.h` and `phy_hal.h`; callers use it to interpret RX/TX PHY metadata and negotiate/filter ratesets.
- Risks/study notes: `is_ofdm_rate()` relies on `rate_info` encoding `BRCMS_RATE_FLAG` as an OFDM marker, which is separate from “basic rate” meaning elsewhere; this header is critical for on-wire PHY encoding semantics, so bitfield misunderstandings propagate broadly.
