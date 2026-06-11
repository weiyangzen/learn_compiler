# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_tkip.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_tkip.c`
Purpose: host-side TKIP implementation, including RC4 per-packet key mixing, ICV handling, and Michael MIC add/verify.
Important symbols/configuration: `struct libipw_tkip_data`; phase1/phase2 mixers (`tkip_mixing_phase1/2`), static `Sbox`, replay check, `IEEE80211_CRYPTO_TKIP_COUNTERMEASURES` flag handling, and crypto ops table `libipw_crypt_tkip`.
Dependencies: ARC4, CRC32, WEXT MIC failure reporting, skb/header helpers, `libipw.h`; disabled entirely in FIPS mode.
Integration role: unlike CCMP/WEP, TKIP uses both MPDU hooks and MSDU hooks because Michael MIC is verified after reassembly/decryption; `libipw_rx` relies on that two-stage contract.
Risks/study notes: crypto is legacy and intentionally blocked under FIPS; RX counters are only committed after MIC verification, which is subtle but important for replay semantics; multiple negative return codes encode specific failures; header/ICV/MIC stripping is manual and fragile if header length accounting is wrong.
