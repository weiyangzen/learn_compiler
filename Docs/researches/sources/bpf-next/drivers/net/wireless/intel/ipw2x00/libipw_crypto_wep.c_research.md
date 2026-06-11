# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_wep.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_crypto_wep.c`
Purpose: host-side WEP implementation using RC4 and CRC32 ICV.
Important symbols/configuration: `struct libipw_wep_data`; IV builder `libipw_wep_build_iv`; per-frame RC4 key = IV + secret key; crypto ops table `libipw_crypt_wep`.
Dependencies: ARC4, CRC32, random IV seeding, `libipw.h`; also disabled in FIPS mode.
Integration role: simplest `libipw` crypto backend, used by classic WEXT `SIOCSIWENCODE` flows and by generic TX/RX encrypt/decrypt hooks.
Risks/study notes: code includes FMS weak-IV avoidance, but WEP remains insecure by design; no replay/MIC protection exists; decrypt path only validates key index and ICV; key length logic accepts up to 13 bytes here, while higher layers decide 40 vs 104-bit usage.
