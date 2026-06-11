# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/ipw.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/ipw.h`
- Purpose: minimal shared header exposing supported cipher suites for the legacy Intel drivers.
- Key symbols: `ipw_cipher_suites[]` contains WEP40, WEP104, TKIP, and CCMP.
- Dependencies/integration: includes `linux/ieee80211.h`; likely used when registering wiphy cipher capabilities.
- Risks/study notes: notable for what is absent as much as present: no newer suites such as GCMP/SAE-related definitions are exposed here, matching the age of this driver family.
