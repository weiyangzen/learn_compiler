# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_security.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_security.h`
- Purpose/role: software security/encryption framework. It defines encryption IDs, `struct security_priv`, PN/key unions, PMKID cache entries, MIC/AES/TKIP/WEP helpers, and utility macros like `GET_ENCRY_ALGO`, `SET_ICE_IV_LEN`, `GET_TKIP_PN`.
- Risks/study: this code manages protocol keys, replay counters, and software crypto fallback, so field semantics are security-critical. Flexible state for group/unicast/BIP keys and TKIP countermeasures should be audited together with MLME and CAM programming before changes.
